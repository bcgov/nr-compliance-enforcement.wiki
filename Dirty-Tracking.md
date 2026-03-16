# Unsaved Changes Warning

This system warns users before they navigate away from a page or close a modal with unsaved changes. It consists of three hooks:

- `useUnsavedChangesWarning` - Top-level hook that intercepts navigation
- `useFormDirtyState` - Tracks dirty state in forms and components
- `useModalDirtyWarning` - Tracks dirty state in Redux-managed modals

---

## How It Works

The system intercepts two types of navigation:
- **Browser-level** (refresh, tab close, URL bar) via `beforeunload`
- **In-app** (React Router Links, programmatic navigation) via a patched `history.pushState`

Dirty state bubbles up from leaf components to the top-level component that owns `useUnsavedChangesWarning`. Each level aggregates its children's dirty state and passes the combined result up to its parent.

Each component is responsible for indicating if the form is dirty or clean, although in some cases (e.g. Modals) the clean state can be derived by user actions.

---

## Quick Reference

| Scenario | Hook | Clear dirty on save/cancel |
|---|---|---|
| Top-level page with TanStack form | `useUnsavedChangesWarning(isDirty)` | `form.reset()` |
| Top-level page with legacy form | `useFormDirtyState()` + `useUnsavedChangesWarning(isAnyDirty)` | `markClean()` |
| Child component bubbling to parent | `useFormDirtyState(onDirtyChange)` | `markClean()` |
| Intermediate aggregator | `useFormDirtyState(onDirtyChange)` + `handleChildDirtyChange` | Handled by children |
| Redux modal | `useModalDirtyWarning()` in parent, `useFormDirtyState(onDirtyChange)` in modal | `onDirtyChange?.(0, false)` + use `submit()` not `close()` |

### Exceptions

- Use `allowNavigation()` before `navigate()` when the component needs to programmatically navigate after save/cancel (e.g. `CaseEdit`) since `form.reset()` and `markClean()` are async and won't propagate before navigation fires
- Use `onDirtyChange?.(0, false)` directly when a component unmounts before the `useEffect` cleanup can fire (rare, mainly in modals)
---

## Page-Level Forms

### TanStack Forms

For components using `@tanstack/react-form`, derive dirty state from the form's `baseStore`:
```typescript
const isDirty = useStore(form.baseStore, (state) =>
  Object.values(state.fieldMetaBase).some((field) => field?.isTouched)
);
```

If the component is the **top-level owner** of the warning, pass `isDirty` directly to `useUnsavedChangesWarning`:
```typescript
const { allowNavigation } = useUnsavedChangesWarning(isDirty);
```

If the component needs to **bubble dirty state up to a parent**, use a `useEffect`:
```typescript
useEffect(() => {
  onDirtyChange?.(0, isDirty);
}, [isDirty]);
```

#### ⚠️ Avoid False Positives on Load

If you use `setFieldValue` in a `useEffect` to populate edit mode defaults, reset the field metadata immediately after to prevent the form from being marked dirty on load:
```typescript
useEffect(() => {
  form.setFieldValue("field", defaultValue);
  form.setFieldMeta("field", (meta) => ({ ...meta, isDirty: false, isTouched: false }));
}, []);
```

#### ⚠️ Clearing Dirty State on Save/Cancel

After a successful save or cancel, call `allowNavigation()` before `navigate()` — do NOT rely on `form.reset()` or `markClean()` as React state updates are async and won't propagate before navigation fires:
```typescript
const { allowNavigation } = useUnsavedChangesWarning(isDirty);

// In your mutation onSuccess:
onSuccess: () => {
  allowNavigation();
  navigate(`/some/path`);
}

// In your cancel handler:
const confirmCancel = () => {
  allowNavigation();
  form.reset();
  navigate(`/some/path`);
};
```

---

### Legacy (Non-TanStack) Forms

For components that don't use a form library, use `useFormDirtyState` and call `markDirty()` in each field's change handler:
```typescript
const { markDirty, isAnyDirty, handleChildDirtyChange } = useFormDirtyState();
useUnsavedChangesWarning(isAnyDirty);

const handleFieldChange = (value: string) => {
  markDirty();
  // ... update state
};
```

Call `markDirty()` only when a value is actually set — not in error branches:
```typescript
// ✅ Correct
const handleSpeciesChange = (selected: Option | null) => {
  if (selected?.value) {
    markDirty();
    setValue(selected.value);
  }
};

// ❌ Wrong - marks dirty even when no value is selected
const handleSpeciesChange = (selected: Option | null) => {
  markDirty();
  if (selected?.value) {
    setValue(selected.value);
  }
};
```

---

## Parent-Child Dirty State Aggregation

When a component has multiple children that can each be dirty, use `handleChildDirtyChange` to aggregate them. Each child must use a **unique index** — if two children share an index, one going clean will overwrite the other's dirty state.
```typescript
// Parent
const { isAnyDirty, handleChildDirtyChange } = useFormDirtyState();
useUnsavedChangesWarning(isAnyDirty);

<CompCoordinateInput
  onDirtyChange={(_, isDirty) => handleChildDirtyChange(0, isDirty)}
/>
<Attachments
  onDirtyChange={(_, isDirty) => handleChildDirtyChange(1, isDirty)}
/>
<OutcomeReport
  onDirtyChange={(_, isDirty) => handleChildDirtyChange(2, isDirty)}
/>
```

The child index is always controlled by the **parent** via the wrapper. Inside the child, the index passed to `onDirtyChange` is ignored:
```typescript
// Child - index 0 is ignored, parent controls the actual index
const { markDirty } = useFormDirtyState(onDirtyChange);
```

### Intermediate Aggregator Components

If you have a component that sits between the top-level and leaf components (e.g. `HWCROutcomeReport`), it needs its own `useFormDirtyState` instance to properly aggregate its children rather than passing `onDirtyChange` straight through:
```typescript
// ❌ Wrong - passes onDirtyChange straight through, children overwrite each other
const HWCROutcomeReport = ({ onDirtyChange }) => (
  <>
    <HWCRAssessments onDirtyChange={onDirtyChange} />
    <HWCRPreventions onDirtyChange={onDirtyChange} />
  </>
);

// ✅ Correct - aggregates children, bubbles combined result to parent
const HWCROutcomeReport = ({ onDirtyChange }) => {
  const { handleChildDirtyChange } = useFormDirtyState(onDirtyChange);
  return (
    <>
      <HWCRAssessments onDirtyChange={(_, isDirty) => handleChildDirtyChange(0, isDirty)} />
      <HWCRPreventions onDirtyChange={(_, isDirty) => handleChildDirtyChange(1, isDirty)} />
    </>
  );
};
```

---

## Sub-Components (Leaf Nodes)

Sub-components like `CompCoordinateInput`, `EarTag`, and `AttachmentUpload` that are always in edit mode and get created/destroyed as part of a parent form should either:

1. Use `useFormDirtyState(onDirtyChange)` and call `markDirty()` only on genuine user interactions — not in `useEffect` initialization logic
2. Or not track dirty state at all if the parent already tracks changes via its own handlers (e.g. `EarTag` inside `CreateAnimalOutcome`)

#### ⚠️ Avoid Marking Dirty on Initialization

Components that receive initial values via props (e.g. `CompCoordinateInput`) must guard against marking dirty during mount. Use an initial values ref to detect genuine user changes:
```typescript
const initialCoordinatesRef = useRef({ x: initXCoordinate, y: initYCoordinate });

// Only mark dirty if coordinates have changed from initial values
if (xCoordinate !== initialCoordinatesRef.current.x || 
    yCoordinate !== initialCoordinatesRef.current.y) {
  markDirty();
}
```

#### ⚠️ markDirty in useCallback

If `markDirty` is called inside a `useCallback`, include it in the dependency array, otherwise it may use a stale closure:
```typescript
const onDrop = useCallback(
  (acceptedFiles: File[]) => {
    // ...
    markDirty();
  },
  [onFileSelect, markDirty], // ✅ include markDirty
);
```

---

## Redux-Managed Modals

Modals opened via `openModal` use `show={isOpen}` and **never unmount** — the unmount cleanup in `useFormDirtyState` will never fire. This means dirty state must be explicitly cleared before closing.

### Setup in the Parent

Use `useModalDirtyWarning` instead of `useFormDirtyState` in the component that opens the modal:
```typescript
const { handleChildDirtyChange, hideCallback } = useModalDirtyWarning();

dispatch(openModal({
  modalType: MY_MODAL,
  data: {
    onDirtyChange: handleChildDirtyChange,
    // ... other data
  },
  hideCallback, // Intercepts X button and backdrop click
}));
```

### Setup in the Modal Component

Read `onDirtyChange` from `modalData` (not from props — it's passed via Redux):
```typescript
const { title, onDirtyChange, ...otherData } = useAppSelector(selectModalData);
const { markDirty } = useFormDirtyState(onDirtyChange);
```

Explicitly clear dirty state before every close path:
```typescript
// On save
const handleSubmit = () => {
  onDirtyChange?.(0, false);
  submit(); // Use submit() not close() to bypass hideCallback
};

// On cancel  
<Button onClick={() => {
  onDirtyChange?.(0, false);
  close();
}}>
  Cancel
</Button>
```

#### ⚠️ Use submit() not close() on Save

`close()` maps to `handleCloseModal` which calls `hideCallback` — this will show the unsaved changes warning even on an intentional save. Use `submit()` instead which bypasses `hideCallback`.

#### ⚠️ TanStack Forms in Modals

If using TanStack Form inside a modal, the `isTouched` flag never resets so you can't use it to detect clean state. Instead track dirty state manually and clear it explicitly:
```typescript
const { markDirty } = useFormDirtyState(onDirtyChange);

const isFormDirty = useStore(form.baseStore, (state) =>
  Object.values(state.fieldMetaBase).some((field) => field?.isTouched)
);

useEffect(() => {
  if (isFormDirty) markDirty();
}, [isFormDirty]);

// On save/cancel - explicitly clear
const handleSubmit = () => {
  onDirtyChange?.(0, false);
  submit();
};
```

---

