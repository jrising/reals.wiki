The Template System, Temple, is in `html/temple.php`.

The Template System fills in variables in templates, which may be stored in files or produced with html-generation functions.  A replacements array specifies the template values, with keys for the template variables, and values which may themselves be arrays.

## Basic Features

* Templates may be defined recursively, and use relative variable names
* Template files are normal php files (and can contain php code)
* Globals, constants, and many other variables are by default available for replacement

## Syntax

Variable replacements are specified as &quot;`${foo}`&quot; or &quot;`${foo[bar]}`&quot; (when a particular element of a sub-array is desired).  Recursive variable inclusion can be specified either in relative terms (e.g. if `$foo` is an array containing `$foo['bar']`, &quot;`${bar}`&quot; may be used in any templates also contained within the $foo array) or absolute terms (e.g., `${foo[bar]}`).  Relative definitions take precedence.

Recursive templates are particularly useful for programmatic generation of html files (and sections thereof).

Suppose a function specifies its replacement array in `$repl['sub']`, so that one such variable is `$repl['sub']['name']`, and that it also returns its own sub-template as an element of this array-- conventionally, `$repl['sub']['']`.

A page-level template can use the variable &quot;`${sub[]}`&quot;, while the `$repl['sub']['']` template can refer directly to &quot;`${name}`&quot;.

A default value can be specified, if none is found in the replacements array.  &quot;`${foo:Hello World!}`&quot; will produce &quot;Hello World!&quot; if there's no `$foo` replacement.

## Templating Functions

* `FileReplace($filename, $repl)`: fills in a template file
* `StringReplace($string, $repl)`: fills in a string template
* `SimpleReplace($string, $fullrepl, $simprepl)`: base function which performs the templating.  The `$fullrepl` variables are allowed to contain templates; `$simprepl` should not.

`FileReplace` and `StringReplace` use the full collection of predefined replacements, including the globals, defined constants, and the contents of `$_SERVER`, `$_COOKIE`, `$_SESSION`, `$_GET`, and `$_POST` when available (and when they don't overwrite specified variables).

The Temple class maintains a collection of global replacements, for which the following functions are avaialble:

* `GetReplaces($key)`: return the current replacement for a given key, or null if it hasn't been provided.
* `SetReplaces($key, $value)`: sets a replacement into the global collection.
* `AddReplaces($key, $value)`: append $value to the current replacement for `$key` (array concatenation or string concatenation if the value already exists; setting it if it doesn't).