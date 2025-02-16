We use **GoogleJavaFormat** for code formatting. Formatting is essential in order to prevent unnecessary changes to be made like extra spaces or blank lines etc. and maintain readability of code. Here the setup of google java formatter is provided for Intellij IDEA and VSCode, for other IDEs search for it's setup guide. 

## GoogleJavaFormat Setup

### IntelliJ IDEA

1. Install the `Google Java Format` plugin from the Marketplace.
2. Set it as the default formatter under `Preferences > Code Style > Java`.

### VS Code

1. Install the `Google Java Format` extension.
2. Add to `settings.json`:

```json
"editor.defaultFormatter": "google.java-format"
```

---