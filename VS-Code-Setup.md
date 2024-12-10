## VSCode Extensions
There are a number of important VS Code extensions that will make things easier for developers working on the project, both complaint and case management side. The following extensions are required and recommended:

Required:
- Prettier: [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- ESLint: [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- GraphQL for VSCode: [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=kumar-harsh.graphql-for-vscode)
- Prisma: [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma)

Optional: 
- Docker: [Install from Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
- Prettier SQL VSCode: [Install from Market place](https://marketplace.visualstudio.com/items?itemName=inferrinizzard.prettier-sql-vscode)
- SonarLint: [Install from Market place](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarlint-vscode)
- GitHub Pull Requests: [Install from Market place](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)

## VSCode Configuration
VSCode needs to be configured for all developer to use the same settings to prevent some of the more egregious merge conflicts, these will be cause predominantly because of whitespace and code formatting as well as line lengths. 

Tab Size: 
- developers should set their tab spaces to a width of 2
![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/5c4d26c6-7d69-43f6-8d96-01143be3d0f0)

Format on Save: 
- developer will need to have the "Format on Save" option enabled so as to make sure that code is properly formatted before being committed
![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/88419c1c-8690-4e61-9db8-c524693d784d)

Indent Size: 
- this should be set to "tabSize" which should be set to 2 spaces, see Tab Size
![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/04cbccad-a236-4bc1-a36b-1a9573bd08cf)

Word Wrap Column:
- This is a similar setting to the Prettier Line with and should be set to be 120 characters as well
![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/aced342c-0bfb-4c0b-9890-3e9e586f3942)

Import module specifier:
- Set auto import using alias path
<img width="500" alt="Screenshot 2024-12-10 at 1 34 07 PM" src="https://github.com/user-attachments/assets/9d75c03c-0903-4822-9fac-d88edc52b70f">


### Prettier
The prettier extension has a number of settings that should be set 

Print With:
- while there is no limit on how much ban be on one line, it is generally a good idea to cap the max line with to keep code readable. This should be set to 120 characters to give enough space for long variable and function names, but not too short where everyline wraps or breaks unnecessarily 
![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/8d3a6180-8532-437a-8a2a-6bab03e29cb5)

Single Attribute Per Line:
- this setting will help make using components more readable when consuming and will place each prop on its own line opposed to all props on a a single line
![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/739f62a4-c2cf-45f3-aa8d-b5ea3e760ae3)

Trailing Commas
- this will ensure that commas are always used

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/ed312489-c63f-420e-aa99-8e21c9cb3106)

### Formatters
To ensure that Prettier is used as a formatter for all languages used in the project you will need to update your ```settings.json``` 
- Press command + shift + p (or ctrl + shift + p on windows)
- Type settings.json (you may need to add '>' at the start)
- you should select the User option

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/100624415/0e244fab-369e-42b4-ba23-d7e1579592c5)

In this settings fill you'll want to copy and paste the included json into your user settings. This will ensure that all of your settings are set, and additionally setup code formatters:

```
"editor.tabSize": 2,
"editor.formatOnSave": true,
"editor.indentSize": "tabSize",
"editor.wordWrapColumn": 120,
"prettier.trailingComma": "all",
"prettier.singleAttributePerLine": true,
"prettier.printWidth": 120,
"[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[scss]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},    
"[graphql]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"typescript.preferences.importModuleSpecifier": "non-relative",
"javascript.preferences.importModuleSpecifier": "non-relative",
```

