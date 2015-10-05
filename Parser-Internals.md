
### Expression Parsing vs. Block Expansion

Imagine a construct like this:

`if isset($someVar) ? $someVar : null: p= $someVar`

**Will the parser expand the block on the first : or the second in the line?**

It will expand it on the first `:`, meaning that it will create an invalid PHP if-statement as well as wrong text.
To avoid this, the parser scans for parenthesis `()` around the expression

This will compile to

```php
<?php if (isset($someVar) ? $someVar) {?>
    <null>
        <p>
            <?=htmlentities(isset($someVar) ? $someVar : '', \ENT_QUOTES)?>
        </p>
    </null>
<?php }?>
```

***Add parenthesis (`()`):***

`if (isset($someVar) ? $someVar : null): p= $someVar`

and the block will expand correctly.

```php
<?php if (isset($someVar) ? $someVar : null) {?>
    <p>
        <?=htmlentities(isset($someVar) ? $someVar : '', \ENT_QUOTES)?>
    </p>
<?php }?>
```