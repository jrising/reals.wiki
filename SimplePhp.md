The core html generation functions create tags with attributes, and maintain indentation.  There are three kinds of tags, corresponding to the three tag generation functions:
* enctag: an &quot;enclosing tag&quot;, which includes content indented on separate lines.
* inltag: an &quot;in-line tag&quot;, which includes content on the same line
* soltag: a &quot;solitary tag&quot; with no content and no closing tag

For example:
```
&lt;ul&gt;
  &lt;li&gt;&lt;img src=&quot;pic.jpeg&quot; /&gt;
&lt;/ul&gt;
```