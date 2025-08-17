# Angular Playwright Schematic Design Document

## Motivation

We require an Angular schematic which does the installation and configuration of Testronautic.

## Generator Location and Structure

The generators will be implemented directly within the `@testronaut/angular` package rather than as a separate package. This decision is based on several key factors:

Since this package is specifically designed for Angular integration, it already has the necessary Angular dependencies and build infrastructure in place. Keeping generators alongside the library code ensures version alignment and makes discovery intuitive for developers who are already using the Angular package.

This approach simplifies distribution and maintenance significantly. When developers install `@testronaut/angular`, they get both the core functionality and the installation tooling in a single package. This eliminates the complexity of managing separate packages, reduces the cognitive load on users, and ensures that generators stay in sync with library updates.

### Generator Structure

```
packages/angular/
├── src/
│   ├── lib/                    # Core library functionality
│   │   ├── angular-transform.ts
│   │   ├── with-testronaut-angular.ts
│   │   └── ...
│   └── generators/             # Nx generators
│       ├── add-testronautic/   # Main generator
│       │   ├── index.ts        # Main generator logic
│       │   ├── schema.json     # Generator schema
│       │   ├── schema.d.ts     # TypeScript interfaces
│       │   └── files/          # Template files
│       │       ├── playwright.config.ts
│       │       ├── e2e/
│       │       │   ├── example.spec.ts
│       │       │   └── utils/
│       │       │       └── test-utils.ts
│       │       └── README.md
│       └── generators.json     # Generator collection
├── package.json
└── project.json
```

## Generator Behavior

The `add-testronautic` generator will provide a comprehensive, automated setup for Playwright testing in Angular projects. Here's how it behaves:

### Command Execution

```bash
# In regular Angular projects
ng add @testronaut/angular

# In Nx workspaces
nx add @testronaut/angular
```

### What Happens When Executed

### Execution Flow

#### **1. Project Selection**

- Prompts user to select target project if multiple exist
- Auto-selects if only one project is available
- Shows error if no valid project is found

#### **2. Package Installation**

- `ng add` automatically installs the package as a dependency
- Installs `@testronaut/angular` (which includes Playwright)
- Adds any required peer dependencies

#### **3. Configuration Setup**

After installation, the schematic/generator sets up two configuration files:

`tsconfig.pw.json` with the following content:

```typescript
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "../../dist/out-tsc",
    "types": ["node"]
  },
  "files": ["playwright.config.ts"]
}
```

A Playwright config with the following content:

```typescript
export default defineConfig(
  nxE2EPreset(__filename),
  withTestronautAngular({
    configPath: __filename,
    testServer: {
      command: 'pnpm nx serve demos-angular --configuration testronaut --port {port} --live-reload false',
    },
  }),
  {
    /* Shared settings for all the projects below. See https://playwright.dev/docs/api/class-testoptions. */
    use: {
      /* Collect trace when retrying the failed test. See https://playwright.dev/docs/trace-viewer */
      trace: 'on-first-retry',
    },

    /* Configure projects for major browsers */
    projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
  }
);
```

There should also be the option (asked via prompt and true by default), that a simple component is created (cooking quiz for Schnitzel recipe) and a test along it.

Only do the `nxE2EPreset`, if we are within an nx workspace.

## How Do We Test It

### Testing Strategy

#### 1. Unit Testing the Schematic

- **Test the schematic logic**: Verify that the schematic correctly generates files and modifies configurations
- **Test schema validation**: Ensure the schematic properly validates input parameters
- **Test error handling**: Verify graceful handling of edge cases and errors
- **Test file generation**: Validate that all generated files have correct content and structure

#### 2. Integration Testing

- **Fresh Angular Project**: Test the schematic in a newly created Angular project
- **Existing Project**: Test the schematic in a project with existing testing infrastructure
- **Nx Workspace**: Test integration with Nx monorepo setups
- **Different Angular Versions**: Test compatibility with Angular 18, 19, and 20.

### Testing Tools and Infrastructure

#### 1. Generator Testing Framework

- **@nx/devkit**: Use Nx's official testing utilities for generators
- **Virtual File System**: Test file generation without touching the actual filesystem
- **Mock Nx workspace**: Simulate Nx workspace environment for testing

#### 2. Playwright Testing

- **@playwright/test**: Use Playwright's own testing framework to test generated configurations
- **Docker Containers**: Use containerized browsers for consistent testing across environments
- **CI Integration**: Test in GitHub Actions or similar CI environments
