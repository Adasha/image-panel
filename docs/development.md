# Development

```sh
npm install
npm start          # build, watch and serve the demo at http://localhost:8000/demo/
                   # and the playground at http://localhost:8000/demo/playground.html
npm run build      # build dist/
npx playwright install chromium firefox   # once
npm test
```

## Versions and releases

Versions follow [semver](https://semver.org/). Until 1.0, a minor version may break things, and the [changelog](../CHANGELOG.md) says how to migrate. Planned work is in the [roadmap](../ROADMAP.md).

Record every user-facing change under `## [Unreleased]` in [CHANGELOG.md](../CHANGELOG.md) as you make it. To release:

```sh
npm version minor   # or patch / major / an exact version, e.g. 0.9.0
git push --follow-tags
npm publish
```

`npm version` builds and runs the tests first. It then bumps `package.json`, turns the Unreleased notes into a dated section, commits, and tags `vX.Y.Z`. It refuses if the Unreleased section is empty. The built files carry the version in a banner comment. Every release goes to npm.
