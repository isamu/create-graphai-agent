# Make a generated project build

Issue: [#17](https://github.com/isamu/create-graphai-agent/issues/17)

- `template/package.json` asks for the same tool versions as this repository. `template/tsconfig.json` needs TypeScript 6.
- `ignoreDeprecations`, `baseUrl` and `paths` go away. `tsc` leaves an alias such as `@/helper` in its output, so a package that used one could not be loaded, and `tsx` hides that in the tests. No template file uses an alias.
- A `lint` script reports problems without fixing them, for CI.
- The template's tests run through `tsx`. `ts-node` and `tsconfig-paths` go away.
- A CI job generates a project, then installs, lints, builds and tests it.

Not included: an npm release.
