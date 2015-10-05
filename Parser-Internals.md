
### Expression Parsing vs. Block Expansion

Imagine a construct like this:

`if isset($someVar) ? $someVar : null: p= $someVar`

**Will the parser expand the block on the first : or the second in the line?**

It will expand it on the first `:`, meaning that it will create an invalid PHP if-statement as well as wrong text.
To avoid this, the parser scans for parenthesis `()` around the expression

***Write it like this:***

`if (isset($someVar) ? $someVar : null): p= $someVar`

and the block will expand correctly.