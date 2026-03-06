# Workspace222

Example repo showing global nx affected issue.

## Steps

- Generate new nx workspace with command
  `npx create-nx-workspace@22 --name workspace22-2 --pm pnpm  --preset react-monorepo --appName my-new-app --bundler webpack --unitTestRunner jest --e2eTestRunner cypress --style css --ci skip`, commit
- Install nx-dotnet with command `nx add @nx/dotnet`, commit
- Add a dotnet console app, commit
- Add is-odd npm package with command `pnpm add is-odd -w`
- Use command `nx show projects --affected`

Output from affected:

- Console1
- @workspace22-2/my-new-app-e2e
- @workspace22-2/my-new-app

## Issue:

Change to pnpm-lock.yaml is treated as a "global" affected change, but this would only potentially impact a javascript app and not a dotnet app.

In the case presented above, package is-odd is not used by any app, but every app is affected.
