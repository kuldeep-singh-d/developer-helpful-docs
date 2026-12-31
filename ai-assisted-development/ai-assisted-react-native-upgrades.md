# What a coding agent should carry across a React Native upgrade

An agent upgrades the package manifest, makes Jest green, then offers to replace the iOS app delegate with the new template. Where does the shop’s notification callback live? If nobody can answer, the next commit may trade a compiler error for silent missed orders.

I chose the historical **0.76.5 → 0.77.0** transition because it has a visible native boundary and reproducible snapshots. Choose a supported destination for a live product. The React Native upgrade guide points to Upgrade Helper for generated-file changes. The 0.77 release introduced a Swift community template; existing Objective-C++ apps can keep their language and adopt the necessary changes. A template deletion is evidence to investigate, never automatic permission to remove an application hook. [React Native · Upgrades](https://reactnative.dev/docs/upgrading) [React Native 0.77 release and Swift template](https://reactnative.dev/blog/2025/01/21/version-0.77)

## Compare the trees the user actually has

Two generated release branches can have different histories. A merge-base comparison can list almost an entire app as added. I compared the endpoint **file trees**, including their blob IDs, under `RnDiffApp/`. The script reads two pinned public GitHub API responses; it needs internet access unless you supply a directory containing the two previously downloaded JSON files named by commit ID. It does not clone, install or edit an app. [Community template snapshots](https://github.com/react-native-community/rn-diff-purge)

<details>
<summary>Compare the pinned community template snapshots directly</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from pathlib import Path
from urllib.request import urlopen
import json
import sys

prefix = "https://api.github.com/repos/react-native-community/rn-diff-purge/git/trees/"
def files(commit):
    if len(sys.argv) > 1:
        data = json.loads((Path(sys.argv[1]) / (commit + ".json")).read_text())
    else:
        with urlopen(prefix + commit + "?recursive=1", timeout=30) as response:
            data = json.load(response)
    assert not data["truncated"]
    return {f["path"][10:]: f["sha"] for f in data["tree"]
            if f["path"].startswith("RnDiffApp/") and f["type"] == "blob"}

before = files("b37a7347bf96e6b7ec364fa5f8d352661e402dbf")
after = files("e8c637e2000c89262ef63d6e791a3c7491c62a32")
changed = [p for p in sorted(before.keys() | after.keys()) if before.get(p) != after.get(p)]
assert len(changed) == 14
for p in changed:
    action = "add" if p not in before else "remove" if p not in after else "modify"
    print(action, p)
```

Local output (Python 3.13.14):

```text
modify Gemfile
modify README.md
modify __tests__/App.test.tsx
modify android/build.gradle
modify ios/Podfile
modify ios/RnDiffApp.xcodeproj/project.pbxproj
remove ios/RnDiffApp/AppDelegate.h
remove ios/RnDiffApp/AppDelegate.mm
add ios/RnDiffApp/AppDelegate.swift
remove ios/RnDiffApp/main.m
remove ios/RnDiffAppTests/Info.plist
remove ios/RnDiffAppTests/RnDiffAppTests.m
modify metro.config.js
modify package.json
```

</details>

Fourteen paths differ. Android’s top-level Gradle file changes. On iOS the snapshot adds a Swift delegate, removes the old delegate and entry point, and changes the Xcode project and Podfile. The removed tests in the generated template are no reason to discard tests from your app. Metro configuration, the package manifest and the template’s own test also change. A change inventory by platform gives the reviewer something small enough to challenge.

> For each differing file, identify the upstream requirement, our app-specific behavior and the smallest merge that preserves both. Trace deep links, notification delegates and custom native packages to their callers. Leave signing identities, bundle IDs, server URLs and stored checkout IDs owned by the app. Surface any uncertain override for review.

## The old order is the acceptance test

Before changing dependencies, install the previous signed build on a test device and create a pending order while offline. Preserve its checkout key, account and quantity as expected evidence. Build the candidate with the project’s existing native settings. Install it *over* that build through an appropriate test distribution path. Reconnect and reconcile the original receipt. An uninstall followed by a clean install would erase the very condition being tested.

| Boundary | Evidence to request |
|---|---|
| JavaScript | Dependency lockfile, bundle generation and the product’s own regression suite |
| Android | Release-like build, app links and notifications on supported OS versions, preserved app data |
| iOS | Linked workspace build, native delegate callbacks, previous-version upgrade and receipt recovery |
| Release | Pilot cohort, server compatibility with both client versions, ability to disable new behavior |

A store rollout pause limits new exposure. It cannot reverse a data migration on devices that already upgraded. Keep reads compatible across the transition and write the new format only when the previous client can be supported or recovery is defined. Decide whether recovery needs a server-side switch or a corrected binary before the first test user upgrades. This repository contains documentation and template evidence. Customer signing, product-specific smoke tests and migration over real previous-version data remain separate acceptance checks.

## Build evidence from the pinned templates

The target template’s Jest render test passed (one suite, one test). On macOS arm64 with JDK 17, the 0.77.0 Android debug APK assembled. CocoaPods installed successfully. The unsigned arm64 iOS Simulator build **failed** under Xcode 27.3 while compiling the `fmt` 11.0.2 pod: its compile-time format string was rejected as a nonconstant expression. The failure occurred in a dependency before any app delegate callback could run.

In a second isolated trial I changed **only the generated fmt target’s C++ language standard** from C++20 to C++17 and repeated the same debug Simulator build under Xcode 27.3. It compiled successfully. This narrows the observed failure to the toolchain/dependency combination in this fixture. A generated Pods project can be regenerated, so a maintained product needs a supported dependency/toolchain choice and its own CI evidence before carrying such an override.

I then built a self-contained release Simulator app with the same isolated dependency change. On an iPhone 17 Pro simulator running iOS 26.4, the stock screen rendered “Welcome to React Native” and identified Hermes and RN 0.77.0. On iOS 27.3 the identical binary was installed and reported a process ID, but returned to the home screen. The crash report showed a UIKit trap in `UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption`. Apple documents the scene life-cycle requirement for newer SDK/runtime combinations. **This candidate fails the iOS 27.3 launch check.** Bring an actual app’s window setup, deep links and notification delivery through the scene migration before approving that target. [Apple TN3187 on migrating to the scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)

The two build checks can be run independently from the template root after installing its JavaScript and native dependencies:

```bash
# Build the Android debug artifact using the template's wrapper.
(cd android && ./gradlew :app:assembleDebug)
```

```bash
# Compile the iOS template for a generic arm64 Simulator without distribution signing.
xcodebuild -workspace ios/RnDiffApp.xcworkspace -scheme RnDiffApp \
  -configuration Debug -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' \
  CODE_SIGNING_ALLOWED=NO ARCHS=arm64 build
```

I also installed the 0.76.5 and 0.77.0 debug APKs in sequence on an isolated API 36 arm64 emulator. The baseline's specified NDK 26.1.10909125 was incomplete locally, so I built that temporary baseline with the installed NDK 27.1.12297006 and recorded the substitution. Between installs I wrote a synthetic record into the app’s private files directory. An in-place `adb install -r` of the target preserved all three values: account `demo`, checkout `synthetic-1` and quantity `2000`. This checked Android package data retention with matching test signatures. Neither template implements order synchronization; a real migration test still needs to read that record through the application and reconcile it with a backend.

## Related reading

- [React Native Native Module and Autolinking Troubleshooting](../react-native/native-module-and-autolinking-troubleshooting.md)
- [React Native Local Storage and Database Migrations](../react-native/local-storage-and-database-migrations.md)
