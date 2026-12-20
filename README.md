# Kyranzo Calculator (Rust)

A touch-friendly Android calculator made with Rust and Macroquad.

## Features
- Addition, subtraction, multiplication and division
- Percentage, decimal input, sign toggle and backspace
- Full-screen responsive keypad
- Division-by-zero error handling
- Animated opening splash screen: "KYRANZO CALCULATOR"
- Splash credit: "Built by Kyranzo • Made with Rust"

## Build an Android APK with GitHub Actions (phone-friendly)

1. Create a GitHub repository and upload the contents of this project.
   - Make sure `.github/workflows/android-apk.yml` is included.
   - If uploading from the GitHub website on mobile, upload the files and folders while preserving their paths. GitHub's web upload may not make it easy to upload a hidden `.github` folder; if needed, create the workflow file using **Add file → Create new file** and enter the path `.github/workflows/android-apk.yml`.
2. Commit the files to the `main` branch.
3. Open the repository's **Actions** tab. The workflow also runs automatically after a push to `main`.
4. Open the latest **Build Android APK** run and wait for it to finish.
5. Under **Artifacts**, download `kyranzo-calculator-android-apk`.
6. Extract the downloaded artifact ZIP to get the `.apk`, then install it on your Android phone. Android may ask you to allow installation from that source.

## Manual local build

Requires Rust, Android SDK and NDK:

```bash
rustup target add aarch64-linux-android
cargo install cargo-quad-apk --locked
cargo quad-apk build --release --target aarch64-linux-android
```

This repository contains source code and a GitHub Actions workflow. It does not contain a precompiled APK.
