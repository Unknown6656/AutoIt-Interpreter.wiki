# AutoIt Extensibility

[⮜ Extended Features](Extended-Features) | [⮨ Back to the Index](Home) | [➤ Tutorial: Creating a plugin](Tutorial-Create-Plugin)

As previously mentioned, the AutoIt Interpreter strives to be as flexible, extensible, and modular as possible. Many aspects of the Interpreter can be changed, including -- but not limited to -- the parsing behaviour, symbol/macro/function resolution and its CLI language.

## Built-in extensions

The Interpreter comes with a few built-in extensions shipped.

[TODO]

A more detailed guide to already built-in extensions and functionality can be found in the article about [the Interpreter's extended features](Extended-Features).

## Custom extensions/plugins

The AutoIt Interpreter currently supports a wide range of extensions / plugins:

- **Custom CLI language packs**<br/>Custom language packs can change various text elements of the command line interface (CLI). This usually contains various error and warning messages -- but not the direct output of the executed AutoIt-script.
- **Directive processors**<br/>[TODO]
- **Statement processors**<br/>[TODO]
- **Line processors**<br/>[TODO]
- **Include resolvers**<br/>[TODO]
- **Pragma processors**<br/>[TODO]
- **Function providers**<br/>[TODO]
- **Macro providers**<br/>[TODO]

[A tutorial on how to create such extensions can be found here](Tutorial-Create-Plugin).



## Custom CLI Language Packs

If you wish to add a new language pack to the interpreter, create a new JSON file and name it `lang-xx.json`, where `xx` is the two-digit country/language code.
The JSON file must contain the `"meta"`- and `"strings"`-sections as follows:

```json
{
    "meta": {
        "code": "xx",
        "name": "my_language",
        "beta": true
    },
    "strings": {
        /* ... */
    }
}
```

Save the JSON language pack file to the folder "`lang/`" (relative to the `autoit3.dll`-binary) in order for them to be used by the Interpreter.
The language pack can then be used as follows:

```bash
$ autoit3 -l xx [...]			# short version
$ autoit3 --lang xx [...]		# long version
```

A list of all required strings for a complete JSON language pack can be found inside existing language packs, e.g. inside `lang-en.json`.

