# Contributing to QDate Android App

Thanks for your interest in improving QDate Android App. Bug reports, feature suggestions, documentation fixes and code contributions are all welcome.

## Reporting bugs and suggesting features

- Search existing issues first to avoid duplicates.
- Use the bug report / feature request templates and include steps to reproduce.
- Never post passwords, API keys, tokens, private URLs or personal data in an issue.

## Development setup

Follow the README: Android Studio (Ladybug or newer) with JDK 17 and Android SDK Platform 35. Keep the Gradle wrapper at 8.9. Build a debug APK with **Build → Build APK(s)** and test login, uploads, chat and back-button behavior on a device or emulator.

## Pull requests

1. Fork the repository and create a branch: `git checkout -b feature/your-feature`
2. Make your change and test it.
3. Commit with a clear message, for example `Fix: short description`.
4. Push your branch and open a Pull Request describing what changed and why.

## Guidelines

- The app is a WebView wrapper: keep the web app as the single source of features.
- Never commit keystores, passwords, `google-services.json` secrets or production credentials.
- Google sign-in must stay in the system browser flow described in the README.
- Test AdMob behavior in debug (test ads) before release builds.

## License

QDate is released under the [MIT License](LICENSE).
