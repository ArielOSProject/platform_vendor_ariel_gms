# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`vendor/ariel_gms` is an ArielOS (LineageOS 22.2 based) vendor project that ships prebuilt microG components instead of Google GMS. The source is not here, only signed APKs plus their AOSP build wiring. It is a `repo` project: `.git` is a symlink into `../../.repo/projects/`, and commits carry Gerrit `Change-Id` trailers.

Modules (all `BUILD_PREBUILT`, `LOCAL_CERTIFICATE := PRESIGNED`, installed to the product partition):

| Dir | Module | Package | Notes |
|---|---|---|---|
| `GmsCore/` | `GmsCore` | `com.google.android.gms` (microG) | privileged; pulls in `privapp-permissions-com.google.android.gms.xml`, `sysconfig-com.google.android.gms.xml`, `microg.xml`; overrides `com.qualcomm.location` |
| `MicrogVending/` | `MicrogVending` | `com.android.vending` (microG companion / fake Play Store) | privileged; pulls in `privapp-permissions-com.android.vending.xml` |
| `GoogleCalendarSync/` | `GoogleCalendarSyncAdapter` | `com.google.android.syncadapters.calendar` | not privileged |

These modules are added to the product in `vendor/ariel/config/ariel_packages.mk` (`PRODUCT_PACKAGES`). A module added here does nothing until it is listed there.

- `GmsCore/microg.xml` is installed to `/system/microg.xml` and holds microG's default preferences (checkin/GCM on, SafetyNet/DroidGuard off, vending licensing/billing on, location sources).
- Both privileged apps need `android.permission.FAKE_PACKAGE_SIGNATURE`. LineageOS grants signature spoofing only to microG, so the package names must stay as they are.
- `LOCAL_USES_LIBRARIES` / `LOCAL_OPTIONAL_USES_LIBRARIES` are wrapped in `math_gt_or_eq $(PLATFORM_SDK_VERSION), 31` so older trees still build. Keep that guard.

## Updating an APK (the usual change)

1. Put the new APK in the module dir, named `<package>-<versionCode>.apk` (e.g. `com.google.android.gms-252432034.apk`), and `git rm` the old one.
2. Update `LOCAL_SRC_FILES` in that dir's `Android.mk`.
3. If the new version declares new privileged permissions, add them to the matching `privapp-permissions-*.xml`. Otherwise the device fails privapp permission enforcement at boot.
4. Commit message style: `Update APKs` / `Update APK to <versionCode>`.

APKs are tracked by Git LFS (`.gitattributes`: `*.apk filter=lfs`). Make sure `git lfs` is installed so new APKs are stored as LFS pointers. Do not try to read or diff APK contents as text.

`.version_code` files in `GmsCore/` and `GoogleCalendarSync/` are stale: the build does not read them and they do not match the shipped APKs.

## Building / verifying

Run from the tree root (`../..`) after `source build/envsetup.sh && lunch <target>`:

- Build a single module: `m GmsCore` (or `m MicrogVending`, `m GoogleCalendarSyncAdapter`)
- Check that it installed: look for `out/target/product/<device>/product/priv-app/GmsCore/` and `product/etc/permissions/privapp-permissions-*.xml`
- Check an APK's version: `aapt2 dump badging <apk> | head -1`

There are no tests or lint in this repo.
