# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## 2026-12-23

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.11`](#workmanager---v01011)
 - [`workmanager_android` - `v0.10.10`](#workmanager_android---v01010)
 - [`workmanager_apple` - `v0.9.12`](#workmanager_apple---v0912)

---

#### `workmanager` - `v0.10.11`

 - **FIX**(android): Flutter no longer warns that the plugin applies the Kotlin Gradle Plugin; the plugin works with and without built-in Kotlin (#743, #747). Requires Flutter 3.44 or newer.
 - **FIX**(apple): declare the `FlutterFramework` Swift Package Manager dependency that future Flutter versions require (#746).

#### `workmanager_android` - `v0.10.10`

 - **FIX**(android): Flutter no longer warns that the plugin applies the Kotlin Gradle Plugin; the plugin works with and without built-in Kotlin (#743, #747). Requires Flutter 3.44 or newer.

#### `workmanager_apple` - `v0.9.12`

 - **FIX**(apple): declare the `FlutterFramework` Swift Package Manager dependency that future Flutter versions require (#746). Requires Flutter 3.41 or newer.

---

## 2026-09-07

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.10`](#workmanager---v01010)
 - [`workmanager_android` - `v0.10.9`](#workmanager_android---v0109)
 - [`workmanager_apple` - `v0.9.11`](#workmanager_apple---v0911)
 - [`workmanager_platform_interface` - `v0.10.5`](#workmanager_platform_interface---v0105)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.10`

---

#### `workmanager` - `v0.10.10`

 - **FIX**(android): background tasks no longer fail ~30 seconds after start on Android 16 when the Dart isolate boots slowly — the background handshake is Dart-initiated again (#738).

#### `workmanager_android` - `v0.10.9`

 - **FIX**(android): background tasks no longer fail ~30 seconds after start on Android 16 when the Dart isolate boots slowly — the worker now waits for a Dart readiness signal instead of sending the task before the isolate is ready (#738).

#### `workmanager_apple` - `v0.9.11`

 - **FIX**: the plugin accepts the new Dart background-channel readiness signal (parity with the Android handshake fix, #738); no user-facing behavior change yet.

#### `workmanager_platform_interface` - `v0.10.5`

 - **FIX**: added the `notifyBackgroundChannelInitialized` host signal backing the Android handshake fix (#738).

---

## 2026-08-20

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.9`](#workmanager---v0109)
 - [`workmanager_android` - `v0.10.8`](#workmanager_android---v0108)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.9`

---

#### `workmanager` - `v0.10.9`

 - **FIX**(android): one-off work no longer stays RUNNING forever on Android 16 when the app is backgrounded during task execution (#732).

#### `workmanager_android` - `v0.10.8`

 - **FIX**(android): one-off work no longer stays RUNNING forever on Android 16 when the app is backgrounded during task execution (#732).

---

## 2026-08-19

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.8`](#workmanager---v0108)
 - [`workmanager_android` - `v0.10.7`](#workmanager_android---v0107)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.8`

---

#### `workmanager` - `v0.10.8`

 - **FIX**(android): expedited work no longer fails when Android 16 revokes a foreground-service permission at runtime (#731).

#### `workmanager_android` - `v0.10.7`

 - **FIX**(android): expedited work no longer fails when Android 16 revokes a foreground-service permission at runtime (#731).

---

## 2026-08-04

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.7`](#workmanager---v0107)
 - [`workmanager_android` - `v0.10.6`](#workmanager_android---v0106)
 - [`workmanager_web` - `v0.2.0`](#workmanager_web---v020)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.7`

---

#### `workmanager` - `v0.10.7`

 - **FEAT**(web): bidirectional message channel between page and background worker (#708).
 - **FIX**(android): make FOREGROUND_SERVICE_DATA_SYNC opt-in (#725).

#### `workmanager_android` - `v0.10.6`

 - **FIX**(android): make FOREGROUND_SERVICE_DATA_SYNC opt-in (#725).
 - **FEAT**(android): fail loudly when a foreground service permission is missing from the merged manifest.

#### `workmanager_web` - `v0.2.0`

 - **FEAT**(web): bidirectional message channel between page and background worker (#708).

---

## 2026-08-04

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.6`](#workmanager---v0106)
 - [`workmanager_android` - `v0.10.5`](#workmanager_android---v0105)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.6`

---

#### `workmanager` - `v0.10.6`

 - **FIX**(android): build with AGP 9 and android.builtInKotlin=false (#722).

#### `workmanager_android` - `v0.10.5`

 - **FIX**(android): build with AGP 9 and android.builtInKotlin=false (#722).

---

## 2026-08-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.5`](#workmanager---v0105)
 - [`workmanager_android` - `v0.10.4`](#workmanager_android---v0104)
 - [`workmanager_apple` - `v0.9.10`](#workmanager_apple---v0910)
 - [`workmanager_platform_interface` - `v0.10.4`](#workmanager_platform_interface---v0104)
 - [`workmanager_linux` - `v0.1.1+1`](#workmanager_linux---v0111)
 - [`workmanager_web` - `v0.1.3+1`](#workmanager_web---v0131)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager_linux` - `v0.1.1+1`
 - `workmanager_web` - `v0.1.3+1`

---

#### `workmanager` - `v0.10.5`

 - **FEAT**(android): progress updates for long-running tasks (#720).

#### `workmanager_android` - `v0.10.4`

 - **FEAT**(android): progress updates for long-running tasks (#720).

#### `workmanager_apple` - `v0.9.10`

 - **FEAT**(android): progress updates for long-running tasks (#720).

#### `workmanager_platform_interface` - `v0.10.4`

 - **FEAT**(android): progress updates for long-running tasks (#720).


## 2026-08-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.4`](#workmanager---v0104)
 - [`workmanager_linux` - `v0.1.1`](#workmanager_linux---v011)

---

#### `workmanager` - `v0.10.4`

 - **FEAT**(linux): workmanager_linux — systemd-based background execution (fixes #324) (#716).

#### `workmanager_linux` - `v0.1.1`

 - **FEAT**(linux): workmanager_linux — systemd-based background execution (fixes #324) (#716).


## 2026-08-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.3`](#workmanager---v0103)
 - [`workmanager_android` - `v0.10.3`](#workmanager_android---v0103)
 - [`workmanager_apple` - `v0.9.9`](#workmanager_apple---v099)
 - [`workmanager_platform_interface` - `v0.10.3`](#workmanager_platform_interface---v0103)
 - [`workmanager_web` - `v0.1.3`](#workmanager_web---v013)

---

#### `workmanager` - `v0.10.3`

 - **FEAT**: work status observation — getWorkInfo across platforms (fixes #194) (#719).

#### `workmanager_android` - `v0.10.3`

 - **FEAT**: work status observation — getWorkInfo across platforms (fixes #194) (#719).

#### `workmanager_apple` - `v0.9.9`

 - **FEAT**: work status observation — getWorkInfo across platforms (fixes #194) (#719).

#### `workmanager_platform_interface` - `v0.10.3`

 - **FEAT**: work status observation — getWorkInfo across platforms (fixes #194) (#719).

#### `workmanager_web` - `v0.1.3`

 - **FEAT**: work status observation — getWorkInfo across platforms (fixes #194) (#719).


## 2026-08-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.2`](#workmanager---v0102)
 - [`workmanager_android` - `v0.10.2`](#workmanager_android---v0102)
 - [`workmanager_apple` - `v0.9.8`](#workmanager_apple---v098)
 - [`workmanager_platform_interface` - `v0.10.2`](#workmanager_platform_interface---v0102)
 - [`workmanager_web` - `v0.1.2`](#workmanager_web---v012)

---

#### `workmanager` - `v0.10.2`

 - **FEAT**(android): expedited work support (#715).

#### `workmanager_android` - `v0.10.2`

 - **FEAT**(android): expedited work support (#715).

#### `workmanager_apple` - `v0.9.8`

 - **FEAT**(android): expedited work support (#715).

#### `workmanager_platform_interface` - `v0.10.2`

 - **FEAT**(android): expedited work support (#715).

#### `workmanager_web` - `v0.1.2`

 - **FEAT**(android): expedited work support (#715).


## 2026-08-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_android` - `v0.10.1`](#workmanager_android---v0101)
 - [`workmanager_apple` - `v0.9.7`](#workmanager_apple---v097)
 - [`workmanager_platform_interface` - `v0.10.1`](#workmanager_platform_interface---v0101)
 - [`workmanager` - `v0.10.1+2`](#workmanager---v01012)
 - [`workmanager_web` - `v0.1.1+1`](#workmanager_web---v0111)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.1+2`
 - `workmanager_web` - `v0.1.1+1`

---

#### `workmanager_android` - `v0.10.1`

 - **FEAT**(android): add ContentUriTrigger constraints (fixes #413) (#709).

#### `workmanager_apple` - `v0.9.7`

 - **FEAT**(android): add ContentUriTrigger constraints (fixes #413) (#709).

#### `workmanager_platform_interface` - `v0.10.1`

 - **FEAT**(android): add ContentUriTrigger constraints (fixes #413) (#709).


## 2026-08-03

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_android` - `v0.10.0+2`](#workmanager_android---v01002)
 - [`workmanager` - `v0.10.1+1`](#workmanager---v01011)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.10.1+1`

---

#### `workmanager_android` - `v0.10.0+2`

 - **FIX**(android): AGP 9 built-in Kotlin compilerOptions (#711).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.1`](#workmanager---v0101)
 - [`workmanager_web` - `v0.1.1`](#workmanager_web---v011)

---

#### `workmanager` - `v0.10.1`

 - **FEAT**(web): service worker based background execution (experimental) (#707).

#### `workmanager_web` - `v0.1.1`

 - **FEAT**(web): service worker based background execution (experimental) (#707).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.10.0+1`](#workmanager---v01001)
 - [`workmanager_android` - `v0.10.0+1`](#workmanager_android---v01001)
 - [`workmanager_apple` - `v0.9.6+2`](#workmanager_apple---v0962)
 - [`workmanager_platform_interface` - `v0.10.0+1`](#workmanager_platform_interface---v01001)

---

#### `workmanager` - `v0.10.0+1`

 - **FIX**(android): notify running callbacks when work is cancelled (fixes #432) (#705).

#### `workmanager_android` - `v0.10.0+1`

 - **FIX**(android): notify running callbacks when work is cancelled (fixes #432) (#705).

#### `workmanager_apple` - `v0.9.6+2`

 - **FIX**(android): notify running callbacks when work is cancelled (fixes #432) (#705).

#### `workmanager_platform_interface` - `v0.10.0+1`

 - **FIX**(android): notify running callbacks when work is cancelled (fixes #432) (#705).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - [`workmanager` - `v0.10.0`](#workmanager---v0100)
 - [`workmanager_android` - `v0.10.0`](#workmanager_android---v0100)
 - [`workmanager_platform_interface` - `v0.10.0`](#workmanager_platform_interface---v0100)

Packages with other changes:

 - [`workmanager_apple` - `v0.9.6+1`](#workmanager_apple---v0961)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager_apple` - `v0.9.6+1`

---

#### `workmanager` - `v0.10.0`

 - **BREAKING** **FEAT**: align minimum Flutter version to 3.38 across packages (prep for 0.10.0) (#701).

#### `workmanager_android` - `v0.10.0`

 - **BREAKING** **FEAT**: align minimum Flutter version to 3.38 across packages (prep for 0.10.0) (#701).

#### `workmanager_platform_interface` - `v0.10.0`

 - **BREAKING** **FEAT**: align minimum Flutter version to 3.38 across packages (prep for 0.10.0) (#701).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.9.3`](#workmanager---v093)
 - [`workmanager_android` - `v0.9.3`](#workmanager_android---v093)
 - [`workmanager_apple` - `v0.9.6`](#workmanager_apple---v096)
 - [`workmanager_platform_interface` - `v0.9.4`](#workmanager_platform_interface---v094)

---

#### `workmanager` - `v0.9.3`

 - **FIX**(ios): run one-off tasks on the main engine to avoid release crash (fixes #653) (#697).
 - **FEAT**(ios): add BGContinuedProcessingTask support (fixes #638) (#700).
 - **FEAT**(android): long-running workers via foreground service (#698).

#### `workmanager_android` - `v0.9.3`

 - **FEAT**(ios): add BGContinuedProcessingTask support (fixes #638) (#700).
 - **FEAT**(android): long-running workers via foreground service (#698).

#### `workmanager_apple` - `v0.9.6`

 - **FIX**(ios): run one-off tasks on the main engine to avoid release crash (fixes #653) (#697).
 - **FEAT**(ios): add BGContinuedProcessingTask support (fixes #638) (#700).
 - **FEAT**(android): long-running workers via foreground service (#698).

#### `workmanager_platform_interface` - `v0.9.4`

 - **FEAT**(ios): add BGContinuedProcessingTask support (fixes #638) (#700).
 - **FEAT**(android): long-running workers via foreground service (#698).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_apple` - `v0.9.5`](#workmanager_apple---v095)
 - [`workmanager` - `v0.9.2+1`](#workmanager---v0921)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.9.2+1`

---

#### `workmanager_apple` - `v0.9.5`

 - **FEAT**(ios): add UIScene lifecycle support (fixes #662) (#696).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.9.2`](#workmanager---v092)
 - [`workmanager_android` - `v0.9.2`](#workmanager_android---v092)
 - [`workmanager_apple` - `v0.9.4`](#workmanager_apple---v094)
 - [`workmanager_platform_interface` - `v0.9.3`](#workmanager_platform_interface---v093)

---

#### `workmanager` - `v0.9.2`

 - **FEAT**(ios): add BGHealthResearchTaskRequest support (fixes #532) (#693).

#### `workmanager_android` - `v0.9.2`

 - **FEAT**(ios): add BGHealthResearchTaskRequest support (fixes #532) (#693).

#### `workmanager_apple` - `v0.9.4`

 - **FEAT**(ios): add BGHealthResearchTaskRequest support (fixes #532) (#693).

#### `workmanager_platform_interface` - `v0.9.3`

 - **FEAT**(ios): add BGHealthResearchTaskRequest support (fixes #532) (#693).


## 2026-08-02

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_apple` - `v0.9.3+2`](#workmanager_apple---v0932)
 - [`workmanager` - `v0.9.1+2`](#workmanager---v0912)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.9.1+2`

---

#### `workmanager_apple` - `v0.9.3+2`

 - **FIX**(ios): restore initialDelay for one-off tasks (#695).


## 2026-08-01

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.9.1+1`](#workmanager---v0911)
 - [`workmanager_android` - `v0.9.1+1`](#workmanager_android---v0911)
 - [`workmanager_apple` - `v0.9.3+1`](#workmanager_apple---v0931)

---

#### `workmanager` - `v0.9.1+1`

 - **FIX**(ios): auto-register BGTask launch handlers for scheduled tasks (#692).

#### `workmanager_android` - `v0.9.1+1`

 - **FIX**(android): honor initialDelay for periodic tasks without a flex window (#691).

#### `workmanager_apple` - `v0.9.3+1`

 - **FIX**(ios): auto-register BGTask launch handlers for scheduled tasks (#692).


## 2026-08-01

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.9.1`](#workmanager---v091)
 - [`workmanager_android` - `v0.9.1`](#workmanager_android---v091)
 - [`workmanager_apple` - `v0.9.3`](#workmanager_apple---v093)

---

#### `workmanager` - `v0.9.1`

 - **FEAT**: support typed Lists/Maps in inputData (fixes #426) (#690).
 - **FEAT**: macOS support via NSBackgroundActivityScheduler (fixes #424) (#689).

#### `workmanager_android` - `v0.9.1`

 - **FEAT**: support typed Lists/Maps in inputData (fixes #426) (#690).

#### `workmanager_apple` - `v0.9.3`

 - **FEAT**: macOS support via NSBackgroundActivityScheduler (fixes #424) (#689).


## 2026-08-01

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.9.0+4`](#workmanager---v0904)
 - [`workmanager_android` - `v0.9.0+3`](#workmanager_android---v0903)
 - [`workmanager_apple` - `v0.9.2`](#workmanager_apple---v092)
 - [`workmanager_platform_interface` - `v0.9.2`](#workmanager_platform_interface---v092)

---

#### `workmanager` - `v0.9.0+4`

 - **FIX**(ios): pass taskName to callback and honor initialDelay for one-off tasks (#687).

#### `workmanager_android` - `v0.9.0+3`

 - **FIX**: remove kotlin-android since AGP 9 supports it https://github.com/fluttercommunity/flutter_workmanager/issues/667 (#682).
 - **FIX**: Failed host lookup, by bumping androidx.work:work-runtime to 2.11.2 and Android minSdkVersion to 23 (#679).
 - **FIX**: NullPointerException by replacing companion FlutterLoader with FlutterInjector singleton (#678).

#### `workmanager_apple` - `v0.9.2`

 - **FIX**(ios): pass taskName to callback and honor initialDelay for one-off tasks (#687).
 - **FIX**(ios): pass inputData to periodic background tasks (#648).
 - **FEAT**: add Swift Package Manager support for iOS (#683).

#### `workmanager_platform_interface` - `v0.9.2`

 - **FEAT**: add Swift Package Manager support for iOS (#683).


## 2026-08-01

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager` - `v0.9.0+4`](#workmanager---v0904)
 - [`workmanager_android` - `v0.9.0+3`](#workmanager_android---v0903)
 - [`workmanager_apple` - `v0.9.2`](#workmanager_apple---v092)
 - [`workmanager_platform_interface` - `v0.9.2`](#workmanager_platform_interface---v092)

---

#### `workmanager` - `v0.9.0+4`

 - **FIX**(ios): pass taskName to callback and honor initialDelay for one-off tasks (#687).

#### `workmanager_android` - `v0.9.0+3`

 - **FIX**: remove kotlin-android since AGP 9 supports it https://github.com/fluttercommunity/flutter_workmanager/issues/667 (#682).
 - **FIX**: Failed host lookup, by bumping androidx.work:work-runtime to 2.11.2 and Android minSdkVersion to 23 (#679).
 - **FIX**: NullPointerException by replacing companion FlutterLoader with FlutterInjector singleton (#678).

#### `workmanager_apple` - `v0.9.2`

 - **FIX**(ios): pass taskName to callback and honor initialDelay for one-off tasks (#687).
 - **FIX**(ios): pass inputData to periodic background tasks (#648).
 - **FEAT**: add Swift Package Manager support for iOS (#683).

#### `workmanager_platform_interface` - `v0.9.2`

 - **FEAT**: add Swift Package Manager support for iOS (#683).


## 2025-08-31

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_android` - `v0.9.0+2`](#workmanager_android---v0902)
 - [`workmanager_apple` - `v0.9.1+2`](#workmanager_apple---v0912)
 - [`workmanager_platform_interface` - `v0.9.1+1`](#workmanager_platform_interface---v0911)
 - [`workmanager` - `v0.9.0+3`](#workmanager---v0903)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.9.0+3`

---

#### `workmanager_android` - `v0.9.0+2`

 - **FIX**: Android initialization bug and iOS 14 availability annotations (#647).

#### `workmanager_apple` - `v0.9.1+2`

 - **FIX**: Android initialization bug and iOS 14 availability annotations (#647).

#### `workmanager_platform_interface` - `v0.9.1+1`

 - **FIX**: Android initialization bug and iOS 14 availability annotations (#647).


## 2025-08-06

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_android` - `v0.9.0+1`](#workmanager_android---v0901)
 - [`workmanager_platform_interface` - `v0.9.1`](#workmanager_platform_interface---v091)
 - [`workmanager` - `v0.9.0+2`](#workmanager---v0902)
 - [`workmanager_apple` - `v0.9.1+1`](#workmanager_apple---v0911)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.9.0+2`
 - `workmanager_apple` - `v0.9.1+1`

---

#### `workmanager_android` - `v0.9.0+1`

 - **FIX**: prevent NullPointerException in BackgroundWorker.getDartTask (#636).

#### `workmanager_platform_interface` - `v0.9.1`

 - **FEAT**: add iOS Swift Package Manager support (#631).


## 2025-08-01

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`workmanager_apple` - `v0.9.1`](#workmanager_apple---v091)
 - [`workmanager` - `v0.9.0+1`](#workmanager---v0901)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `workmanager` - `v0.9.0+1`

---

#### `workmanager_apple` - `v0.9.1`

 - **FEAT**: add iOS Swift Package Manager support (#631).


## 2025-07-31

### Changes

---

Packages with breaking changes:

 - [`workmanager` - `v0.9.0`](#workmanager---v090)
 - [`workmanager_android` - `v0.9.0`](#workmanager_android---v090)
 - [`workmanager_apple` - `v0.9.0`](#workmanager_apple---v090)
 - [`workmanager_platform_interface` - `v0.9.0`](#workmanager_platform_interface---v090)

Packages with other changes:

 - There are no other changes in this release.

---

#### `workmanager` - `v0.9.0`

 - **REFACTOR**: replace debug mode with extensible hook-based system (#630).
 - **REFACTOR**: Migrate internal interfaces to pigeon (#613).
 - **FIX**: resolve critical null handling crashes from contributor reports (#626).
 - **FEAT**: Migrate to federated plugin architecture (#611).
 - **BREAKING** **FIX**: resolve issue #622 - periodic tasks running at incorrect frequencies (#628).

#### `workmanager_android` - `v0.9.0`

 - **REFACTOR**: replace debug mode with extensible hook-based system (#630).
 - **REFACTOR**: Migrate internal interfaces to pigeon (#613).
 - **FIX**: resolve critical null handling crashes from contributor reports (#626).
 - **FEAT**: Migrate to federated plugin architecture (#611).
 - **BREAKING** **FIX**: resolve issue #622 - periodic tasks running at incorrect frequencies (#628).

#### `workmanager_apple` - `v0.9.0`

 - **REFACTOR**: replace debug mode with extensible hook-based system (#630).
 - **REFACTOR**: Migrate internal interfaces to pigeon (#613).
 - **FEAT**: Migrate to federated plugin architecture (#611).
 - **BREAKING** **FIX**: resolve issue #622 - periodic tasks running at incorrect frequencies (#628).

#### `workmanager_platform_interface` - `v0.9.0`

 - **REFACTOR**: replace debug mode with extensible hook-based system (#630).
 - **REFACTOR**: Migrate internal interfaces to pigeon (#613).
 - **FEAT**: Migrate to federated plugin architecture (#611).
 - **BREAKING** **FIX**: resolve issue #622 - periodic tasks running at incorrect frequencies (#628).

