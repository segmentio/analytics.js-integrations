# analytics.js-integrations

Yarn/lerna monorepo of the Analytics.js browser destination integrations. Each integration lives in
`integrations/<name>/` and is published as its own npm module. Changes must stay fully backwards
compatible. See `README.md` for contribution rules (per-integration version bump and `HISTORY.md` entry).

## Commands

Run from the repo root unless noted (see `package.json`):

- Install: `yarn`
- Test one integration: `cd integrations/<name> && yarn test` (Karma, browser based)
- Test changed integrations: `yarn test`
- Lint changed integrations: `yarn lint` (eslint, config in `.eslintrc`)
- Build: `yarn build`
- Local test harness: `yarn --cwd tester install && yarn dev`

CI runs through `.buildkite/pipeline.yml`.
