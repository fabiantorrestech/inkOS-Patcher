# 3. Use zxing-android-embedded for QR unlock

Date: 2026-11-29

## Status

Accepted

## Context

The app drawer lock offers the same unlock methods as Curbox, including scanning a QR code or barcode. inkOS has the camera permission but no scanner. The options were zxing-android-embedded (the library Curbox already uses, runs fully offline, about 0.5 MB with zxing core), Google ML Kit barcode scanning (needs Google Play services or a much larger bundled model, and some e-ink devices ship without Play services), or writing a scanner on top of CameraX and zxing core (more code to keep working across inkOS releases). inkOS's minSdk is 26, above the library's minimum of 24.

## Decision

We will add `com.journeyapps:zxing-android-embedded:4.3.0` and only in the `drawer-lock-qr` patch, which registers the QR method with the lock from `app-drawer-toggle` (see ADR 2). The dependency hunk in `app/build.gradle.kts` lives only in that patch.

## Consequences

QR unlock matches Curbox's behavior and works without Google services. The library has had no release since 4.3.0 (2021), so if a future Android or AGP version breaks it, the fix is to drop the patch or move to CameraX with zxing core; the other lock methods do not depend on it. The Gradle hunk is the most conflict-prone part of the patch set, and keeping it in its own patch means a conflict there cannot block the lock or the profiles. The APK grows by roughly half a megabyte.
