Allium uses [fluent](https://projectfluent.org/) for localization.

The locale files can be found at [.allium/locales](https://github.com/goweiwen/Allium/tree/main/assets/root/.allium/locales).

## Adding a new language

1. Copy the `en-US` folder at [.allium/locales](https://github.com/goweiwen/Allium/tree/main/assets/root/.allium/locales) into a new folder matching the language code of the new language.
2. Translate the keys using [fluent](https://projectfluent.org/fluent/guide/).
3. (Optionally) Test your new language on [the playground](https://projectfluent.org/play/).
4. Add a `lang-<LANGUAGE_CODE>` field with the native language name to the en-US `langs.ftl` file \(not the new language!\): [.allium/locales/en-US/langs.ftl](https://github.com/goweiwen/Allium/blob/main/assets/root/.allium/locales/en-US/langs.ftl)
4. [Create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) with your changes.