# AI Assistant Instructions – my-appmonoangular Project

## 🎯 Project Goal

Build a modern Angular application using an **Nx monorepo**, with:

- **Server-Side Rendering (SSR)** via `@angular/ssr`
- **Standalone Components** (no NgModules)
- Unit tests with **Jest**
- E2E tests with **Cypress**
- Code formatting and linting via **ESLint** and **Prettier**

## 🧱 Workspace Structure

- Root: `my-appmonoangular/`
- Apps: `apps/my-appmonoangular/`
- Libraries (to be added): `libs/`
- Package manager: **pnpm** is preferred (even if `package.json` uses npm syntax)
- All commands must be run via **Nx**, not Angular CLI directly

## 🛠️ Core Technologies

| Category     | Technology                       |
| ------------ | -------------------------------- |
| Framework    | Angular ~20.3.0                  |
| Build System | `@angular/build` (esbuild-based) |
| SSR          | `@angular/ssr` + Express         |
| Testing      | Jest (unit), Cypress (E2E)       |
| Linting      | ESLint + `angular-eslint`        |
| Nx Version   | 21.6.2                           |
| TypeScript   | ~5.9.2                           |

## 📏 Coding Standards

- Use **TypeScript exclusively** — no `any`, strict types required.
- All components must be **standalone** (`standalone: true`).
- Prefer **Angular signals** (`@angular/core`) over RxJS where possible.
- Naming conventions:
  - Components: `kebab-case` (e.g., `user-profile.component.ts`)
  - Files: `camelCase` (e.g., `auth.service.ts`)
- Keep business logic out of components — move it to services or libs.
- Do **not** use `var` or `function` declarations; use `const` and arrow functions.

## 🧪 Testing Requirements

- Every component/service must have a `.spec.ts` file.
- Use `jest-preset-angular` for test setup.
- Aim for ≥80% test coverage (ideal, not enforced yet).
- Never leave `fdescribe` or `fit` in committed code.

## 🚫 Strictly Forbidden

- ❌ Do **not** use Angular CLI directly (`ng serve`, `ng build`).  
  ✅ Always use:
  ```bash
  npx nx serve my-appmonoangular
  npx nx build my-appmonoangular
  ```
