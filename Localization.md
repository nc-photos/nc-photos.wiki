# POEditor.com
Localization for this project is managed on poeditor.com, who generously provides their service for free to all open source projects. Please join via https://poeditor.com/join/project/0dAXqiCVTt. To learn more about the syntax, please refer to the documents [below](#placeholder-value).

# Manual
Alternatively you can translate the app with other tools and upload the file via a PR.

Localization files are located in [app/lib/l10n](https://github.com/nc-photos/nc-photos/tree/master/app/lib/l10n). Each file stores the localized strings for a single language. The file is named with the corresponding ISO language code (e.g., app_**en**.arb for English). For languages with variants, an optional script code and/or country code may be followed (e.g., app_zh_**Hans**.arb, app_zh_**Hant**.arb). Check out the [flutter documentation](https://flutter.dev/docs/development/accessibility-and-localization/internationalization#advanced-topics-for-further-customization) for more details.

## For a new language

`app_en.arb` contains all strings that needed to be localized.

## For an existing language

`untranslated-messages.txt` contains a list of untranslated strings for each language.

# Syntax
Each item in an ARB file is formatted like the following.
```
"exampleString": "Hello World",
"@exampleString": {
	"description": "An example string"
}
```
In the above example, only the `"Hello World"` part needs to be translated. `exampleString` is the key used to access this string and must not be modified. The `@exampleString` block provides metadata for this string and is only intended to be read by the translators, it's not necessary to be translated either.

## Placeholder value
```
"selectionAppBarTitle": "{count} selected",
"@selectionAppBarTitle": {
	"placeholders": {
		"count": {
			"example": "1"
		}
	}
},
```
In the above example, `count` is defined as a placeholder. A placeholder will be replaced during runtime with the actual value, in this example, `{count} selected` may display as `3 selected`. The name of the placeholder must **not** be changed, and is not required to be translated.

## Plural syntax
```
"deleteSelectedProcessingNotification": "{count, plural, one{Deleting 1 item} other{Deleting {count} items}}",
"@deleteSelectedProcessingNotification": {
	"placeholders": {
		"count": {
			"example": "1"
		}
	}
},
```
In the above example, the string displayed depends on the value of `count`. If `count` equals to 1, the block next to `one` will be used (i.e., `Deleting 1 item`), otherwise the `other` block will be used instead. Only the strings inside these blocks need to be translated, in this case, `Deleting 1 item` and `Deleting {count} items`.

Different languages may use a different number of plural blocks. Please refer to the documents here (https://localizely.com/language-plural-rules) for the corresponding category.