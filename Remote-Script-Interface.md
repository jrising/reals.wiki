#summary Common interface for interacting with remote scripts

= Introduction =

As long as we are using Perl, we will need some PHP files which can communicate some way other than function arguments and return values.  This document describes a standard for doing that, implemented through `reals/mech/ios.php::CallScript` (for command-line called scripts) and `reals/mech/ios.php::CallWebScript` (for scripts that take GET arguments and display their results).

See `scripts/promocode.php` for a good example of a remotely called script.

= Input =

Command line scripts take arguments of the form `$key=$value` (using quotes around the key=value unit as needed).
Web scripts use standard GET or POST arguments.  To create a script that can take all input methods, you can use the following code at the top of your script:

{{{
if (isset($argv) && $argv) {
    for ($i = 1; $i < count($argv) ; $i++) {
        $it = split("=", $argv[$i]);
        $_GET[$it[0]] = $it[1];
    }
    if (isset($_GET['REMOTE_ADDR'])) {
        $_SERVER['REMOTE_ADDR'] = $_GET['REMOTE_ADDR'];
    }
}

$form = $_GET + $_POST;
}}}

= Output =

The general output syntax for our remote scripts is:
{{{
  name=value [tab] name=value [tab] name=value ...
  name=value [tab] name=value [tab] name=value ...
  ...
}}}

This is interpreted into a number-keyed array (0 indexed) containing string-keyed arrays (from the "name" elements).