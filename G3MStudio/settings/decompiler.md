# Decompiler settings

The **Decompiler** category sets how G3MStudio writes GML when it decompiles code. Settings > Decompiler.

A note at the top of the category says what these settings do: "These settings change how code looks when it is decompiled. The code tab on screen shows the change at once; the game itself does not change until you edit and save code."

Each setting has a name in your language, and a tooltip with the text of the **What it does** column below. Switches are checkboxes. Text values are boxes that save when you leave them. A code tab on screen shows a change at once; a tab with unsaved edits keeps its text until you save or discard it.

A value equal to the default is not stored, so `decompiler` in [settings.json](settings-file.md) holds only what you changed (by the key in the tables). A value that does not fit is ignored and the default stays.

## Layout

| Setting | Key | Default | What it does |
| --- | --- | --- | --- |
| **Indent with** | `IndentString` | four spaces | The text placed before each nested line, for example four spaces or one tab. Leave it empty for no indent. |
| **End statements with a semicolon** | `UseSemicolon` | on | Off: semicolons are left out where the code stays clear without them. |
| **Opening brace on the same line** | `OpenBlockBraceOnSameLine` | off | On: if (foo) {   Off: the { goes on its own line below. Applies to if, else, loops, switch, try, functions, structs and enums. |
| **No braces around a one-line body** | `RemoveSingleLineBlockBraces` | off | On: an if or loop whose body is one line is written without { }. For if with else, both parts must be one line. |
| **Put enums at the top of the code** | `MacroDeclarationsAtTop` | off | Off: enum declarations go at the bottom of the code. |

## Empty lines

| Setting | Key | Default | What it does |
| --- | --- | --- | --- |
| **Empty line after local variables** | `EmptyLineAfterBlockLocals` | on | Adds an empty line after the var declarations at the start of a block. |
| **Empty line around enums** | `EmptyLineAroundEnums` | on | Adds an empty line between the enum declarations and the rest of the code. |
| **Empty line around if, switch, try and loops** | `EmptyLineAroundBranchStatements` | off | Adds empty lines before and after these statements, except at the start or end of a block. |
| **Empty line before each case** | `EmptyLineBeforeSwitchCases` | off | Adds an empty line before each case of a switch, except the first. |
| **Empty line after each case** | `EmptyLineAfterSwitchCases` | off | Adds an empty line after each case of a switch, except the last. |
| **Empty line around functions** | `EmptyLineAroundFunctionDeclarations` | on | Adds empty lines before and after each function declaration. |
| **Empty line around static blocks** | `EmptyLineAroundStaticInitialization` | on | Adds empty lines before and after the static variable block of a function. |

## Cleanups

| Setting | Key | Default | What it does |
| --- | --- | --- | --- |
| **Clean up try and catch** | `CleanupTry` | on | Removes the extra jumps the compiler adds to try, catch and finally. Turn it off if a try block looks wrong: GameMaker's compiler has bugs here, so the cleaned result can differ from what runs. |
| **Turn a trailing if-else into continue** | `CleanupElseToContinue` | on | In a loop, an if-else that ends the body is written with continue where that reads shorter. |
| **Show default argument values** | `CleanupDefaultArgumentValues` | on | Writes function (a, b = 1) instead of the checks the compiler makes for a missing argument. |
| **Write built-in arrays without [0]** | `CleanupBuiltinArrayVariables` | on | Writes alarm instead of alarm[0] where the compiler added the index itself. |
| **Use accessors for data structures** | `CleanupDataStructureAccessors` | on | Writes list[\| 0] and map[? key] instead of ds_list_find_value and the other get and set calls. |
| **Use accessors for struct variables** | `CleanupStructVariableAccessors` | on | Writes s[$ name] instead of variable_struct_get and variable_struct_set. |
| **Tidy local variable declarations** | `CleanupLocalVarDeclarations` | on | Moves var declarations to where the variable is first set, so the code reads closer to how it was written. |
| **Use template strings** | `CleanupTemplateStrings` | on | Writes $"Score: {score}" instead of string() calls, in games whose GameMaker version supports it. |
| **Write colours as #RRGGBB** | `UseCSSColors` | on | On: colour numbers are written as #RRGGBB, as in HTML. Off: they stay in GameMaker's own blue, green, red order. |

## Enums, names and warnings

| Setting | Key | Default | What it does |
| --- | --- | --- | --- |
| **Declare the enums found in the code** | `CreateEnumDeclarations` | on | Adds enum declarations for the enum values the code uses, so it can compile again on its own. |
| **Name of the enum for unknown values** | `UnknownEnumName` | `UnknownEnum` | Values that match no known enum go into an enum with this name. It must be a valid GML name. |
| **Name of an unknown enum value** | `UnknownEnumValuePattern` | `Value_{0}` | {0} is replaced by the number, for example Value_{0} gives Value_3. |
| **Name of an argument with no known name** | `UnknownArgumentNamePattern` | `arg{0}` | {0} is replaced by the argument's position, for example arg{0} gives arg0. |
| **Show decompiler warnings as comments** | `PrintWarnings` | on | Adds a comment where the decompiler was not sure the result matches the original code. |
| **Decompile code with leftover stack data** | `AllowLeftoverDataOnStack` | on | On: such code is decompiled with a warning. Off: it fails to decompile, which shows where the result may be wrong. |

## Example: braces

With **Opening brace on the same line** off and **No braces around a one-line body** off (the defaults):

```gml
if (hp <= 0)
{
    instance_destroy();
}
```

With both on:

```gml
if (hp <= 0)
    instance_destroy();
```

With only **Opening brace on the same line** on:

```gml
if (hp <= 0) {
    instance_destroy();
}
```

## What the text values accept

- **Indent with** may be empty. Other text values may not be empty.
- A pattern (**Name of an unknown enum value**, **Name of an argument with no known name**) must contain `{0}`.
- **Name of the enum for unknown values** must start with a letter or underscore and hold only letters, digits and `_`.

A box with an invalid text returns to the last good value.

## GameMaker versions

The settings change how code is written, not what it does. The one exception is **Clean up try and catch**: GameMaker's compiler has bugs in try blocks, so a cleaned block can differ from what runs, and saving it changes the game. Settings a game cannot use are skipped for it: template strings, for example, are written only for GameMaker versions that support them.

## Restore defaults

Clears `decompiler`, so every setting returns to the library default.

## See also

- [Code editor](../code/code-editor.md)
- [Code entries](../code/code-entries.md)
- [Default values](defaults-table.md)
