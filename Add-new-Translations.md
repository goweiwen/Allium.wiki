Allium uses [fluent](https://projectfluent.org/) for localization.

The locale files can be found at [.allium/locales](https://github.com/goweiwen/Allium/tree/main/static/.allium/locales).

## Adding a new language

1. Clone or download the Allium respository.
2. Open the [static/.allium/locales/en-US/langs.ftl](https://github.com/goweiwen/Allium/blob/main/static/.allium/locales/en-US/langs.ftl) and add a new line with the native language name. e.g. `lang-zh-TW = 繁體中文 (台灣)`
3. Copy the `en-US` folder at [static/.allium/locales](https://github.com/goweiwen/Allium/tree/main/static/.allium/locales) into a new folder matching the language code of the new language (e.g. `zh-TW`).
4. Open your language folder (e.g. `zh-TW`) and update `main.ftl`, `activity-tracker.ftl` with your translations.
5. [Create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) with your changes. Example PR: https://github.com/goweiwen/Allium/pull/43

## Syntax

The syntax for fluent should be self-explanatory, but you can read the [guide](https://projectfluent.org/fluent/guide/text.html) for more information.

You can also test your new language on [the playground](https://projectfluent.org/play/).