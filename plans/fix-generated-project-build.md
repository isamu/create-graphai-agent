# Make a generated project build

Issue: [#17](https://github.com/isamu/create-graphai-agent/issues/17)

- `template/package.json` asks for the same tool versions as this repository. `template/tsconfig.json` needs TypeScript 6.
- `ignoreDeprecations` and `baseUrl` go away. `paths` works without `baseUrl`.
- The template's tests run through `tsx`. `ts-node` and `tsconfig-paths` go away.
- A CI job generates a project, then installs, lints, builds and tests it.

Not included: an npm release.
