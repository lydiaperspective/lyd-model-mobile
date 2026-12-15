# Lyd Model Mobile

A touchscreen-first Android 3D modelling app with a hardware-accelerated OpenGL ES viewport, focused on printable designs and STL export.

## Current MVP
- Kotlin + Jetpack Compose, Android 16 target (API 36), min API 26.
- Touch-oriented, responsive editor with an OpenGL ES 2.0 perspective 3D renderer, depth testing, mesh geometry and directional lighting.
- Collapsible tools panel for a less cluttered canvas.
- Adjustable side-panel width on wider layouts.
- Full-screen focus mode that keeps the model workspace front and centre.
- Add cube, sphere and cylinder primitives.
- Orbit the camera by dragging empty workspace; pinch to zoom.
- Real triangle meshes for cubes, spheres and cylinders, rendered with a depth buffer.
- Perspective camera, directional shading and a 3D workplane grid.
- Camera direction presets: top, bottom, front, back, left, right and home/isometric.
- Select and drag objects on the workplane; perspective projection updates as the camera rotates.
- Enter exact width, depth and height values in millimetres using numeric fields.
- Use one-millimetre X/Y/Z position nudges for controlled object placement.
- Selected objects display a highlighted bounding outline, corner edit dots, and colour-coded XYZ axis guides.
- Duplicate and delete objects.
- Export combined geometry as an ASCII STL using Android's document picker.

## Build

Open this repository in Android Studio with JDK 17 and Android Gradle Plugin 8.9.1. Allow Gradle sync, then run the app on an Android device or emulator with API 26+.

## Install and update with Obtainium

Lyd Model Mobile publishes a rolling development APK as a GitHub prerelease named **Development build**. Obtainium can monitor this release and install each new APK.

### One-time maintainer setup: signing key

The development APK must be signed with the same private key for every release. The GitHub Actions workflow expects four repository Actions secrets:

- `ANDROID_SIGNING_KEYSTORE_BASE64` — Base64-encoded contents of a dedicated JKS signing keystore.
- `ANDROID_SIGNING_STORE_PASSWORD` — keystore password.
- `ANDROID_SIGNING_KEY_ALIAS` — key alias.
- `ANDROID_SIGNING_KEY_PASSWORD` — key password.

Create a dedicated key for Model Mobile (do not reuse the Slice Mobile key). Keep the keystore and passwords backed up securely and never commit them:

```bash
keytool -genkeypair -v -keystore lyd-model-dev.jks -alias lyd-model-dev -keyalg RSA -keysize 4096 -validity 10000
base64 -w0 lyd-model-dev.jks
```

Add the four values under GitHub repository **Settings → Secrets and variables → Actions → New repository secret**. Use the alias entered above. Losing this key prevents Android from installing future updates over builds signed with it.

The workflow assigns an increasing Android version code and publishes the signed APK as `lyd-model-dev.apk` on the rolling `dev` prerelease. Pull requests produce unsigned-debug test artifacts only; they do not replace the Obtainium release. Successful builds of `main` move the `dev` tag and replace the APK asset.

### Add Model Mobile in Obtainium

1. Install Obtainium from its [official GitHub releases](https://github.com/ImranR98/Obtainium/releases).
2. Open Obtainium and choose **Add App**.
3. Enter `https://github.com/lydiaperspective/lyd-model-mobile` as the app source.
4. Select **GitHub Releases** as the source type.
5. Enable **Include prereleases**. The rolling `dev` release is deliberately marked as a prerelease.
6. If an APK asset filter is available, set it to `^lyd-model-dev\.apk$`.
7. Confirm that the selected asset is exactly `lyd-model-dev.apk`, add the app, and use **Check for updates** to verify detection.

Obtainium checks and downloads updates; Android still displays its normal installation confirmation where required.

### Switching from an earlier Android Studio/debug build

Android only permits an in-place update when the new APK is signed with the same signing certificate as the installed app. A build installed directly from Android Studio is usually signed with a different debug certificate than the stable development key used for Obtainium releases.

If Android reports a signature or package conflict, preserve any app data you need before uninstalling the earlier build. Uninstalling can delete local app data. Then install `lyd-model-dev.apk` through Obtainium. Future releases signed with the same development key should update in place.

## Roadmap
1. Make the on-canvas XYZ move arrows and corner resize handles directly draggable; add camera pan, a draggable view cube, grid snapping, and improved object hit-testing.
2. Undo/redo command history and native project save/open.
3. Boolean union/subtract/intersect and mesh validation.
4. Import STL/OBJ, grouping, alignment, precise numeric transforms and measurement tools.
5. Binary STL export, quality presets and printability checks.

The viewport uses a hardware-accelerated OpenGL ES 2.0 renderer with perspective projection, depth testing, lit triangle meshes, orbit controls and camera presets. The current renderer supports cube, sphere and cylinder primitives; advanced mesh editing and boolean operations are not yet implemented. The STL exporter independently generates triangle meshes for the supported primitives.
