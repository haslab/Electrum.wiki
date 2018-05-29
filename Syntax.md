_spec_ ::= `module` _qualName_ [ `[` _name_,+ `]` ] _import_* _paragraph_*

_import_ ::= `open` _qualName_ [ `[` _qualName_,+ `]` ] [ `as` _name_ ]

paragraph ::= sigDecl | factDecl | funDecl | predDecl | assertDecl | checkCmd

sigDecl ::= [ `var` ] [ `abstract` ] [ mult ] `sig` name,+ [ sigExt ] `{` varDecl,* `}` [ block ]

sigExt ::= `extends` qualName | `in` qualName [ `+` qualName ]*

mult ::= `lone` | `some` | `one`

decl ::= [ `disj` ] name,+ `:` [ `disj` ] expr

_varDecl_ ::= [ `var` ] _decl_

_factDecl_ ::= `fact` [ _name_ ] _block_

_assertDecl_ ::= `assert` [ _name_ ] _block_

_funDecl_ ::= `fun` _name_ [ `[` _decl_,* `]` ] `:` _expr_ `{` _expr_ `}`

_predDecl_ ::= `pred` _name_ [ `[` _decl_,* `]` ] _block_

_expr_ ::= const | qualName | `@`name | `this` | unOp expr | expr binOp expr | expr arrowOp expr 
   | expr `[` expr,* `]` | expr [ `!` | `not` ] compareOp expr | expr ( `=>` | `implies` ) expr `else` expr 
   | quant decl,+ blockOrBar | `(` expr `)` | block | `{` decl,+ blockOrBar `}` | expr`'`

_const_ ::= `none` | `univ` | `iden`

_unOp_ ::= `!` | `not` | `no` | mult | `set` | `~` | `*` | `^` 
   | `eventually` | `always` | `after` | `once` | `historically` | `previous`

_binOp_ ::= `||` | `or` | `&&` | `and` | `<=>` | `iff` | `=>` | `implies` | `&` | `+` | `-` | `++` | `<:` | `:>` | `.` 
`   | `until` | `release` | `since` | `trigger`

_arrowOp_ ::= [ _mult_ | `set` ] `->` [ _mult_ | `set` ]

compareOp ::= `in` | `=` 

letDecl ::= name `=` expr

block ::= `{` expr* `}`

blockOrBar ::= block | `|` expr

quant ::= `all` | `no` | mult

checkCmd ::= `check` qualName [ scope ]

scope ::= `for` number [ `but` typeScope,+ ] | `for` typeScope,+

typeScope ::= [ `exactly` ] typeNumber ( qualName | `Time` ) 

typeNumber ::= number | number`..`number

qualName ::= [ `this/` ] ( name`/` )* name
