# Translation and terminology guide

This guide covers Android UI translations for InteractiveChecklists. It complements the
general contribution guide and the tracking issue [#11](https://github.com/arn-c0de/InteractiveChecklists/issues/11).

## 1. Add a language pack

1. Use the Android locale qualifier for the language: `values-fr` for French, `values-pt` for
   Portuguese, `values-ja` for Japanese, or `values-zh-rTW` for Traditional Chinese (Taiwan).
2. Copy `app/src/main/res/values/strings.xml` into the new directory and translate the text.
3. Keep every `name` attribute unchanged. Do not rename keys to match the translated text.
4. Preserve placeholders and formatting exactly, including `%1$s`, `%1$d`, `%2$.1f`, `%%`,
   HTML tags, and escaped characters. Reorder numbered placeholders only when the language
   requires it, while keeping the same numbers.
5. If a string is marked `translatable="false"`, leave it unchanged. Product names, protocol names,
   acronyms and some DCS-specific terms may intentionally remain in English.
6. Add the language to the `languages` list in
   `app/src/main/java/com/example/checklist_interactive/ui/settings/SettingsScreen.kt`.
   Use the same language code as `PreferencesManager` (for example, `zh-CN` for the existing
   `values-zh-rCN` resources). Add a `language_<name>` string to `values/strings.xml`
   and translate it in every existing locale (`values-de`, `values-es`, `values-vi`,
   `values-zh-rCN`) so the language selector is fully localized.

Android can select the resource directory automatically, but the settings list is what lets a
user choose the language explicitly inside the app.

## 2. Translate meaning, not individual words

- Use concise UI wording. Buttons, menu items and status labels often have limited space.
- Keep the tone consistent with the existing checklist and aviation screens.
- Prefer standard terminology used by pilots, controllers and maintenance crews in the target
  language over literal machine translation.
- Do not translate DCS module names, aircraft designations, protocol names or other proper
  nouns unless the project already has an established localized form.
- Preserve warning severity. A caution, warning and emergency should not all become the same
  word.

### Aviation terminology starting point

| English term | Translation guidance |
|---|---|
| checklist | Use the standard aviation checklist term, not a generic “task list”. |
| checklist item | Distinguish a checklist row from a navigation tab or file. |
| checked / unchecked | Use the natural state labels for a checklist item. |
| flight plan | Use the operational term for a planned route, not a document plan. |
| waypoint | Use the standard navigation term. |
| leg | One segment between two waypoints; avoid translating as a body part. |
| heading | The direction the aircraft nose points. |
| track | The actual path over the ground; keep it distinct from heading. |
| bearing | A direction to or from a reference point. |
| airspeed / ground speed | Keep these two speed concepts distinct. |
| altitude | Use the standard term and preserve the referenced unit/setting. |
| vertical speed | Keep distinct from altitude and ground speed. |
| runway / taxiway / apron | Use the local airport-marking terminology; do not interchange them. |
| clearance | A controller authorization, not “cleaning”. |
| traffic | Use the standard ATC/traffic term in context. |
| fuel | Keep quantity units and warnings consistent with the app setting. |
| DataPad | Can remain a product/feature name; translate surrounding labels and explanations. |

If a term has several accepted translations, use one consistently within a language and note the
choice in the PR so reviewers can build a glossary.

## 3. Validate the resources

From the repository root:

```bash
python3 scripts/TranslationStringTools/check_translations.py --lang fr --show-identical
```

Replace `fr` with the locale being checked. The checker reports missing, obsolete, empty and
potentially untranslated strings. For a complete pack, aim for no missing or empty strings before
requesting review.

The checker uses the resource folder suffix, so region-qualified locales are written as
`zh-rCN` / `zh-rTW` here, while the app settings use `zh-CN` / `zh-TW`.

Then run the usual Android checks when the local SDK is available:

```bash
./gradlew test lint
```

For a settings-language change, also open Settings and verify that the language can be selected,
the activity recreated, and the main checklist and DataPad screens do not truncate badly.
Screenshots are helpful but not required for a translation-only PR.

## 4. Documentation translations

The project documentation under `docs/` is separate from Android strings. Translate a
complete page only when it can be maintained; add the page to the appropriate navigation file
(`docs/docnavigation.md` and, for English pages, `docs/EN/docnavigation.md`). Do not mix a partial
documentation translation into an unrelated string-resource PR.

## 5. Pull request scope

- One language or one documentation improvement per PR is easiest to review.
- Link the relevant issue or language checklist item.
- State the locale, coverage check, tests run, and any terms that need native-speaker review.
- Disclose any AI assistance used for drafting translations so a human fluent in the language
  can review aviation terminology before merge.
