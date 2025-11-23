# npm Deep Dependencies Demo

## Purpose
Demonstrates npm packages with extremely deep dependency trees for SBOM analysis testing.

## What It Demonstrates
- **Deep dependency chains**: 10-15+ levels of transitive dependencies
- **Complex npm ecosystem**: Build tools, compilers, frameworks, testing libraries
- **npm/Node.js ecosystem**: How JavaScript packages create extensive dependency graphs

## Packages Included

### webpack (^5.89.0)
- **Depth**: 12-15+ levels
- **Why deep**: Module bundler with loaders, plugins, optimization tools
- **Example chain**: webpack → webpack-cli → commander → various utilities

### @babel/core (^7.23.6)
- **Depth**: 10-12 levels
- **Why deep**: JavaScript compiler with parsers, generators, plugins
- **Example chain**: @babel/core → @babel/parser → @babel/types → lodash variants

### react-scripts (^5.0.1)
- **Depth**: 15+ levels
- **Why deep**: Create React App scripts with webpack, babel, eslint, jest, etc.
- **Example chain**: react-scripts → webpack → multiple loaders → babel → plugins

### eslint (^8.56.0)
- **Depth**: 10-12 levels
- **Why deep**: Linting tool with parsers, rules, formatters
- **Example chain**: eslint → @eslint/eslintrc → espree → acorn variants

### typescript (^5.3.3)
- **Depth**: 8-10 levels
- **Why deep**: TypeScript compiler with type checking and compilation
- **Example chain**: typescript → various internal modules

### next (^14.0.4)
- **Depth**: 12-15+ levels
- **Why deep**: React framework with webpack, babel, routing, optimization
- **Example chain**: next → webpack → babel → postcss → multiple plugins

### jest (^29.7.0) [devDependency]
- **Depth**: 12-15+ levels
- **Why deep**: Testing framework with babel, coverage tools, assertion libraries
- **Example chain**: jest → @jest/core → jest-config → babel-jest → @babel/core

### @testing-library/react (^14.1.2) [devDependency]
- **Depth**: 8-10 levels
- **Why deep**: Testing utilities with DOM testing library dependencies
- **Example chain**: @testing-library/react → @testing-library/dom → @babel/runtime

## Expected SBOM Characteristics
- **Total dependencies**: 1,000-2,000+ packages (npm is notorious for deep trees)
- **Dependency depth**: Maximum 15-20 levels
- **Ecosystems detected**: npm
- **License variety**: Mix of MIT, BSD, Apache-2.0, ISC
- **Scoped packages**: Many @-prefixed packages (@babel, @jest, @testing-library, etc.)

## Usage with GitHub Dependency Graph
1. Push this repository to GitHub
2. Enable Dependency Graph in repository settings (Settings → Security & analysis)
3. GitHub will automatically parse `package.json`
4. Analyze with SBOM Play to see the full dependency tree

## Testing Notes
- npm dependency trees are typically the deepest among all ecosystems
- GitHub Dependency Graph may take several minutes to process due to the size
- The actual dependency count can vary significantly based on version resolution
- Some packages may have peer dependencies that create additional depth
- `node_modules` folder is not needed for GitHub Dependency Graph to work

