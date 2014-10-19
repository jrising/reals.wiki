Access/Drupal/NormaTec/SoundSpectrum

[[Forms System Todos]]

`FORMS:`
                `fields:`
                                `field =&gt; alias: field comes from table &lt;alias&gt;`
                                `field =&gt; array: field is result of generation function`
                                `field =&gt; value: field is constant &lt;value&gt;`
                `relations:`
                                `alias =&gt; table: dataset is unrestricted &lt;table&gt;`
                                `alias =&gt; array: dataset is join/constant set`
                `data:`
                                `alias =&gt; array{field =&gt; value}: where constraint or constants`

                                `{ alias =&gt; { table =&gt; alias, field =&gt; ( field | value ) } }`

                `function is arrays(key =&gt; func(id, fields, relations, filter, results),`
                `executed in order and adding their results to array(key =&gt; results).`
                `Must contain at least one element 'return' for final value`

                `controls: { title =&gt; { cid =&gt; control } }`
                `msgs: { ctrl[id] =&gt; [ true | false | message ] } }`

                `test: f($formobj, &amp;$form) = $msgs`
                `proc: f(&amp;$formobj, $form, $msgs, $isInsert, $data) = bool`

`CONTROLS:`
                `class:`
                `label:`
                `id:`
                `value:`
                `desc:`
                `make: f($class, $label, $id, $value, $desc, ...) = $ctrl`
                          `creates a control`
                `form: f($ctrl, $form = array(), $message = &quot;&quot;) = $repl`
                          `displays a control, potential with an alternative default value`
                          `and a message`
                          `default: display form[id] if exists, else value`
                `test: f($ctrl, &amp;$form) = $message`
                          `test if a control can be set to a given value`
                          `$message is string for error; true for valid, false for no change`
                          `default: require scalar, if value provided`
                `proc: f(&amp;$ctrl, $form) = $sqlarr`
                          `process a value, entered into the control`
                          `default: set value internally and externally`
                `view: f($ctrl) = $repl`
                          `display a control as a static displayed value`
                          `default: display value if scalar`

The form and view functions produce &quot;replacement arrays&quot; which contain formatted html as well as raw data.  Each form/view function provides information on what replacement arguments it supplies, so you can use them in your own formatting.

Common replacements:
        script: javascript to be used with the form
        *[form]: full display of the form
