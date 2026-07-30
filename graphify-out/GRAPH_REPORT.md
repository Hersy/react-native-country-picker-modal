# Graph Report - /Users/santiagoheilborn/src/local/react-native-country-picker-modal  (2026-07-30)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 382 nodes · 549 edges · 54 communities (21 shown, 33 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 16 edges (avg confidence: 0.74)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `851cfec3`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Country Picker Components
- Country List UI
- Country Data Context
- App Modal Components
- TypeScript Compiler Options
- Project Dependencies
- Build and Data Scripts
- Expo App Configuration
- Jest Test Configuration
- Country Data Transformation
- Development Dependencies
- TypeScript Project Config
- Project Documentation
- File Minification Utilities
- Babel Core
- Babel ESLint Parser
- Babel Jest Integration
- Babel Environment Preset
- Babel Expo Preset
- ESLint Core
- ESLint Prettier Config
- ESLint Import Plugin
- ESLint JSDoc Plugin
- ESLint React Plugin
- Husky Git Hooks
- Jest Testing Framework
- Jest Expo Preset
- JSON Support
- Prettier Code Formatter
- React DOM
- React Native Framework
- React Native Web
- React Test Renderer
- Jest Type Definitions
- Node Emoji Types
- React Type Definitions
- React Native Types
- React Test Renderer Types
- TypeScript Language
- TypeScript ESLint Plugin
- TypeScript ESLint Parser
- World Countries Data
- Web Modal Typings
- App Icon Assets
- Splash Screen Assets
- Country Provider Pattern

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 30 edges
2. `scripts` - 22 edges
3. `react-native` - 19 edges
4. `expo` - 13 edges
5. `Props` - 13 edges
6. `CountryContextParam` - 11 edges
7. `CountryPickerProps` - 11 edges
8. `Country` - 11 edges
9. `getCountriesAsync()` - 10 edges
10. `CountryCode` - 10 edges

## Surprising Connections (you probably didn't know these)
- `AnimatedModal()` --references--> `react`  [EXTRACTED]
  src/AnimatedModal.tsx → package.json
- `CountryModal()` --references--> `react`  [EXTRACTED]
  src/CountryModal.tsx → package.json
- `useContext()` --references--> `react`  [EXTRACTED]
  src/CountryContext.ts → package.json
- `CountryModalProvider` --references--> `react`  [EXTRACTED]
  src/CountryModalProvider.tsx → package.json
- `FlagType` --references--> `CountryCode`  [EXTRACTED]
  src/Flag.tsx → src/types.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Project Governance and Standards** — code_of_conduct, license, github_funding, github_stale, issue_template [EXTRACTED 0.90]

## Communities (54 total, 33 thin omitted)

### Community 0 - "Country Picker Components"
Cohesion: 0.11
Nodes (22): CountryFilter(), CountryFilterProps, styles, CountryModal(), CountryPicker(), CountryPickerProps, RenderCountryFilterProps, renderFilter() (+14 more)

### Community 1 - "Country List UI"
Cohesion: 0.07
Nodes (27): react, react, useContext(), CountryItem(), CountryItemProps, CountryList(), CountryListProps, { height } (+19 more)

### Community 2 - "Country Data Context"
Cohesion: 0.12
Nodes (34): CountryContext, CountryContextParam, DEFAULT_COUNTRY_CONTEXT, CountryInfo, CountryMap, DataCountry, DEFAULT_FUSE_OPTION, getCountriesAsync() (+26 more)

### Community 3 - "App Modal Components"
Cohesion: 0.08
Nodes (18): OptionProps, styles, react-native, AnimatedModal(), { height }, Props, CloseButtonProps, styles (+10 more)

### Community 4 - "TypeScript Compiler Options"
Cohesion: 0.06
Nodes (34): dom, esnext, ./node_modules/@types, ./@types, compilerOptions, allowSyntheticDefaultImports, alwaysStrict, declaration (+26 more)

### Community 5 - "Project Dependencies"
Cohesion: 0.06
Nodes (32): @callstack/react-theme-provider, fuse.js, node-emoji, author, bugs, url, dependencies, @callstack/react-theme-provider (+24 more)

### Community 6 - "Build and Data Scripts"
Cohesion: 0.09
Nodes (22): scripts, build, cleaning, config:dev, config:npm, data:cca2, data:emoji, data:image (+14 more)

### Community 7 - "Expo App Configuration"
Cohesion: 0.10
Nodes (19): backgroundColor, expo, androidStatusBar, description, icon, ios, name, orientation (+11 more)

### Community 8 - "Jest Test Configuration"
Cohesion: 0.12
Nodes (16): jest, moduleFileExtensions, modulePathIgnorePatterns, preset, testEnvironment, testMatch, transform, ^.+\\.(js|jsx|ts|tsx)$ (+8 more)

### Community 9 - "Country Data Transformation"
Cohesion: 0.20
Nodes (7): countries, flags, isCca2, isEmoji, isRegion, isSubRegion, newcountries

### Community 10 - "Development Dependencies"
Cohesion: 0.22
Nodes (9): babel-cli, eslint-plugin-prefer-arrow, expo, gh-pages, devDependencies, babel-cli, eslint-plugin-prefer-arrow, expo (+1 more)

### Community 11 - "TypeScript Project Config"
Cohesion: 0.22
Nodes (8): App.tsx, expo/tsconfig.base, node_modules, src, ./typings.d.ts, exclude, extends, include

### Community 13 - "File Minification Utilities"
Cohesion: 0.50
Nodes (3): fs, minify(), stringify()

## Knowledge Gaps
- **181 isolated node(s):** `styles`, `name`, `description`, `slug`, `privacy` (+176 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **33 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `Development Dependencies` to `Country List UI`, `Project Dependencies`, `Babel Core`, `Babel ESLint Parser`, `Babel Jest Integration`, `Babel Environment Preset`, `Babel Expo Preset`, `ESLint Core`, `ESLint Prettier Config`, `ESLint Import Plugin`, `ESLint JSDoc Plugin`, `ESLint React Plugin`, `Husky Git Hooks`, `Jest Testing Framework`, `Jest Expo Preset`, `JSON Support`, `Prettier Code Formatter`, `React DOM`, `React Native Framework`, `React Native Web`, `React Test Renderer`, `Jest Type Definitions`, `Node Emoji Types`, `React Type Definitions`, `React Native Types`, `React Test Renderer Types`, `TypeScript Language`, `TypeScript ESLint Plugin`, `TypeScript ESLint Parser`, `World Countries Data`?**
  _High betweenness centrality (0.232) - this node is a cross-community bridge._
- **Why does `react-native` connect `App Modal Components` to `Country Picker Components`, `Country List UI`, `Project Dependencies`?**
  _High betweenness centrality (0.169) - this node is a cross-community bridge._
- **Why does `keywords` connect `Project Dependencies` to `App Modal Components`?**
  _High betweenness centrality (0.156) - this node is a cross-community bridge._
- **What connects `styles`, `name`, `description` to the rest of the system?**
  _181 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Country Picker Components` be split into smaller, more focused modules?**
  _Cohesion score 0.10512820512820513 - nodes in this community are weakly interconnected._
- **Should `Country List UI` be split into smaller, more focused modules?**
  _Cohesion score 0.07254623044096728 - nodes in this community are weakly interconnected._
- **Should `Country Data Context` be split into smaller, more focused modules?**
  _Cohesion score 0.11561561561561562 - nodes in this community are weakly interconnected._