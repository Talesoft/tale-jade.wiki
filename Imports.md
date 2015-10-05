### Include Filters

Included content can be filtered by adding a filter-name to the command

`include:markdown some-markdown-file.md`

If the `filterMap` option of the `Compiler` contains a key with the extension of the desired file with a value of the filter to use, you can omit the file extension

`$compiler = new Compiler(['filterMap' => ['md' => 'markdown']])`

`include:markdown some-markdown-file`

This works vice-versa, meaning that if you include a `.md`-file and you got your `filterMap` set correctly, it will append the filter automatically

`include some-markdown-file.md`


This is pretty awesome to include styles and scripts in your HTML-result

`include some-style.css`

will automatically convert to `<style>{some-style.css content}</style>`

`include some-script.js`

will automatically convert to `<script>{some-script.js content}</script>`

`include some-script.php`

will automatically convert to `<?php {some-script.php content} ?>`


### extends vs. include

In Node.js-Jade, you have include's and extends'.
In Tale-Jade, there's both commands as well, but we list them as **Imports**.
Why?

Internally, `include` and `extends` work exactly the same.
They are resolved before *anything*  else.
The code's nodes contained in the included or extended Jade-file will be inserted at the point where the include was issued. The include node itself will be removed after that.

The only real difference between those two is, that `extends` can only be used at the beginning of a file and allows no kind of **filter manipulation**