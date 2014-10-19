The Reals Error System:

The error system is built on the following premises:

1. When errors happen, functions should continue to provide return values to allow processing to continue as well as possible.
1. Error status can be contained in a global repository, and should have as much information as possible.
1. After page is generation is complete, the script can look at unresolved errors, and either display a message at the top of the page, or (beyond a certain threshold) display a special error page, and email the administrators about the errors.

[[Error Handling Example]]

## Error Generation Functions

The error functions perform the following actions:

1. Increase the error state
1. Add an error entry to the error repository, with traceback information
1. Return the new error's id

Error functions are called like `EFailure(EC_SOME_CLASS, &quot;format string&quot;, sprintf arguments, ...);`

The main difference between EWarning, EFailure, and EFatal is the error level.  Multiple calls to these calls will increase the error level progressively higher, so that multiple EWarning can result in an EFailure or EFatal error level.  The additive factor for each level is defined in the =errors.php= file.  The EFatal function also terminates script execution.

Classes are less specific than specific errors, and are used to determine which message to display to the user, if an error message is to be displayed (defined in `errclasses.php`).  Alternatively, the class may be a function name as a string with implementations for each of the following arguments:
* ECARG_START: called when the error is thrown
* ECARG_CLASS: called to determine if the error is of a particular class
* ECARG_CONTN: called as a continuation of the processing from when the error was called
* ECARG_CLEAN: called when the error is removed

## Examples

* `ENotice($class, $errstr, ...)`

```
  return ENotice(EC_COMP_MISSING, &quot;Component %d is missing.&quot;, $id);
  ...
  if (IsError(EC_COMP_MISSING)) {
     return &quot;Missing Component.&quot;;
  }
```

* `EWarning($class, $errstr, ...)`

```
EWarning(EC_DATABASE_DATA, &quot;The %s column was unexpectedly null.&quot;, $colname);
```

* `EFailure($class, $errstr, ...)`

```
EFailure(EC_LICENSE_INVALID, &quot;The license code entered is invalid.&quot;);
```

* `EFatal($class, $errstr, ...)`

Terminates script execution.  If you want to perform any actions, make sure that you override the fexit function.

```
EFatal(EC_DATABASE, &quot;Connection to the database failed!&quot;);
```

* `ECascade($errid, $class, $errstr, ...)`

Adds additional information to an existing error, without increasing the error level.

```
return EFatal(EC_DATABASE, &quot;Connection to the database failed!&quot;);
...
if ($errid = IsError(EC_DATABASE)) {
   return ECascade($errid, EC_COMP_MISSING, &quot;Component %d could not be retrieved.&quot;, $id);
}
```

* `EError($level, $class, $errstr, ...)`

Core error registering function.

```
return EError(EL_WARNING / 10, &quot;The system seems slow; consider stalling.&quot;);
```

## Error Handling Functions

* `GetErrors($class, $level)`

Returns an array of error ids when the given class (or null for all classes) and error level (or null for all levels).

* `IsError($class, $level)`

Checks if an error occurred within the given class $class of at least a severity level $level.  If $class is null, any class is considered.  Returns the first error satisfying those conditions.

* `ErrorMessage($errid)`

Returns a admin-readable message for this error.

* `UserErrorMessage($errid)`

Returns a user-readable message for this error.

* `ErrorBacktrace($errid)`

Returns the backtrace for this error.

* `HandleError($errid)`

Remove a given error condition from the error state, because it has been handled by a catch process.