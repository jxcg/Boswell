# Boswell

Boswell explores whether a clinician can turn a recorded consultation into a draft note and check it against the transcript without sending anything off the Mac.

Today the prototype shows only a colour key: *Verified*, *Check* and *Unsupported*. The labels describe how well the transcript supports a statement, not whether it is medically correct. The app does not yet transcribe audio or draft notes. **Fictional data only; not for patient use.**

## Run it

On macOS 27 or later with Xcode 27, run these commands from the repository root:

```sh
brew install xcodegen
xcodegen generate
open Boswell.xcodeproj
```

In Xcode, select **Boswell → My Mac** and press **Run**. For optional signing, set `DEVELOPMENT_TEAM` and `PRODUCT_BUNDLE_IDENTIFIER` in the untracked `Config/Signing.xcconfig`, then regenerate the project.

See the [build and test commands](CONTRIBUTING.md#local-checks) for the Mac app and portable Core package.
