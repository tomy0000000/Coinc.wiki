## Setup

## Developing

## Release

1. Make sure the test action passed for the previous commit
2. Remove alias connections in `info.plist` and alias trigger icons
3. Bump version numbers in the source code
4. Export the bundled package and replace it in the root directory
5. Commit with `🔖 release: VERSION`
6. Publish the release note with the version tag on GitHub as a pre-release, with a copy of the bundle
7. Manual testing
8. Change label from pre-release to Latest
