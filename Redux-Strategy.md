# Background

When the NatSuite project began a decision was made to use Redux for state management and Redux Persist to optimize load times in order to avoid fetching the    Redux infrastructure exists for the following functions within the application:

* Code table management
* Complaints and complaint outcomes
* Attachments
* Application and session state (User profile, configuration, feature flags, default zone/region)
* UI state (Modal launching, spinners, sidebar, active tabs, etc.)

With the introduction of investigations the product has moved towards the following patterns instead of relying on Redux:

* Tanstack Query with GraphQL
* React router useSearchParams for managing list filters
* Local useState for component state
* local <Modal> for launching modals

# Updated Guidance

With the exception of Code tables, the existing Redux footprint should not be expanded without due consideration.   Factors such as implementation time could be considered as viable reasons to make a small expansion to the existing store.

New Modals should not be launched via openModal as this violates the Redux rule that state must be serializable.  

# Migration Path and Opportunites

The following migration path away from Redux could be considered in priority order:

* Address low hanging fruit and quick wins by removing the following from Redux:
  * Replace URL management such as investigationListUrl with useSearchParams
  * Create a useLocalStorage hook or similar to track things like sidebar position, active tab, list vs. map view etc
* Build hooks to wrap certain functionality.  
  * useOfficers for officers and the current user.  The slices and reducers can probably be removed now that this is stored in the shared schema
  * useCodeTables for codetable lookups.   For code tables exposed through GQL skip the legacy backend passthrough and get from cm backend directly.   Slices and Reducers can be be removed.  For REST code tables, leave them in redux.  This will also affect Redux persist, and some effort should be spent to ensure the GQL query caching is being leveraged effectively for code tables in order to keep loading times within Natsuite to a minimum.
* Remove openModal functionality and refactor using <modal> in the required components

Once these are done this should pretty much isolate redux to the complaints area which could be done as part of a larger refactor that consolidate into a single backend however this is a significant effort and may not add commensurate value. 



