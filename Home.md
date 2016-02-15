Welcome to the cjdns-osx wiki!

## Versioning
- the app will always be the same version as cjdroute(i.e. 17.3)

## Building
- rake task that builds cjdroute and git clones into a temp dir and compiles -- TODO (for now place a binary in the Xcode project that will be placed into the app bundle /Contents/Version/-CJDROUTE_MAJOR_VERSION-/bin via copy files build phase)
- rake last that parses the CJDROUTE_MAJOR_VERSION by calling ./cjdroute -- version and update the .xcodeproj Info.plist via semver etc -- TODO for now hardcode the version
- rake task that generates the template .cjdroute file -- TODO (for now place .cjdroute file in the Xcode project and add it to the app via copy files build phase)
- rake tasks are called within the .travis.yml script: phase