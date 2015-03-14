#summary Functions for generating tables from database queries and arrays

= Introduction =

These functions display a table of the data from an array or query, with some nice options.

= Details =

To display something other than the simple data elements in a column, provide an element in the $funcs argument with the name of the column.  This is called as $func($keyData, $columnData, $wholeRow).  For arrays, $keyData is the row's key; for SQL queries, $keyData is the row number.  A common use for this to display a linked title from an ID column.  You can hide a column by setting $func for that column to NULL.

SQL queries may be filtered and sorted by the values in certain columns (this functionality hasn't been added to the array table displayer yet).

Filtering occurs after the query, so that the query does not need to be changed by the script.  To turn on filtering, set $kTable_showFilter to a non-empty value.  Generally, it is an with keys as column names and values as functions which map values to possible selectable filter classes (functions from the $funcs array are usually appropriate).  In addition, if the value is empty, filtering is disabled for that column.  If the value is 1, a textbox for searching is displayed.  For text searching, simply typing a phrase filters for only those entries that have that phrase; including % or _ changes the behavior such that it acts as a "like" comparison in sql.

= DisplayUtilityBlock =

Display an input table, which posts its results back to the current page.  It takes a $contents array, each element of which is a section of the table, with the keys defining titles.  These sections in turn are arrays of the input lines in that section, which are arrays of the various elements that can be shown in a line.  In general, each row of the table may have the following elements.

|| NAME || ----- FORM ELEMENTS ----- ||
|| NOTE ||                DESC ||

= CreateOptionsFromArray and CreateOptionsFromQuery =

Create a string of lines of the form
   `<option value="key">value</option>`
for a select form element.