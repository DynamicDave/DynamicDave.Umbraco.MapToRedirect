# DynamicDave.Umbraco.MapToRedirect

Turns a CSV of old and new URLs into redirects in Umbraco's own redirect list, for moving an old website to Umbraco: a Map to Redirect dashboard in the Content section with a test run before anything changes, an optional CSV generator that matches the old site's sitemap to the pages of the new site, and a history with undo.

The backoffice UI is localized in English, Dutch, German, French and Danish (`src/DynamicDave.Umbraco.MapToRedirect/Client/src/localization`).

Backoffice package for Umbraco 17, 18 and 19 (`DynamicDave.Umbraco.MapToRedirect`). See [the package README](src/DynamicDave.Umbraco.MapToRedirect/README.md) for what it does, configuration and limitations.

## Versions and branches

| Umbraco | Package version | Branch |
| --- | --- | --- |
| 19 | 19.x | `main` |
| 17 and 18 | 18.0.x | `umbraco-17-18` |

`main` always carries the newest Umbraco major; older lines keep their own branch for fixes.

## License

MIT, see [LICENSE](LICENSE).
