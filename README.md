
# Zynq

**Personal finance for Android.**

[![Stars](https://img.shields.io/github/stars/zdroppp0-art/Zynq?style=flat-square)](https://github.com/zdroppp0-art/Zynq/stargazers)
[![Forks](https://img.shields.io/github/forks/zdroppp0-art/Zynq?style=flat-square)](https://github.com/zdroppp0-art/Zynq/network/members)
[![Issues](https://img.shields.io/github/issues/zdroppp0-art/Zynq?style=flat-square)](https://github.com/zdroppp0-art/Zynq/issues)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/zdroppp0-art/Zynq/android.yml?branch=main&style=flat-square)](https://github.com/zdroppp0-art/Zynq/actions/workflows/android.yml)

---

## About

Zynq is an Android personal finance app built with Kotlin. It helps you record income and expenses, review transactions, and keep your financial activity organized.

## Features

- Income and expense tracking
- Transaction history
- Financial summaries
- Calendar
- Reminders
- Data backup

## Tech stack

- **Kotlin** — primary language
- **Android SDK** — Android platform
- **Gradle** — build system

## Build from source

### Requirements

- Android Studio
- JDK 17
- Android SDK (API 35)
- Gradle

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/zdroppp0-art/Zynq.git
   cd Zynq
   ```

2. Extract the Android project:

   ```bash
   unzip ZYNQ_etapa11.zip -d extracted
   ```

3. Open the project directory:

   ```bash
   cd extracted/ZYNQ
   ```

4. Build the debug APK:

   ```bash
   gradle assembleDebug
   ```

The APK will be generated in:

```text
app/build/outputs/apk/debug/
```

## Downloads

There is no stable release published yet. Check [GitHub Actions](https://github.com/zdroppp0-art/Zynq/actions) for available build artifacts and [Releases](https://github.com/zdroppp0-art/Zynq/releases) for published versions.

## Project status

Zynq is currently in development. Features and implementation may change between updates.

## Contributing

- [Open an issue](https://github.com/zdroppp0-art/Zynq/issues)
- [Submit a pull request](https://github.com/zdroppp0-art/Zynq/pulls)

## License

Zynq is licensed under the [MIT License](LICENSE).
