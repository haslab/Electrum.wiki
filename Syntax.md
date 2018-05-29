spec ::= `module` qualName [ `[` name,+ `]` ] import* paragraph*

import ::= `open` qualName [ `[` qualName,+ `]` ] [ `as` name ]

paragraph ::= sigDecl | factDecl | funDecl | predDecl | assertDecl | checkCmd

sigDecl ::= [ `var` ] [ `abstract` ] [ mult ] `sig` name,+ [ sigExt ] `{` varDecl,* `}` [ block ]

sigExt ::= `extends` qualName | `in` qualName [ `+` qualName ]*

mult ::= `lone` | `some` | `one`

decl ::= ?[? disj ?]? name,\+ : ?[? disj ?]? expr

varDecl ::= ?[? var ?]? decl

factDecl ::= fact ?[? name ?]? block

assertDecl ::= assert ?[? name ?]? block

funDecl ::= fun name ?[? [ decl,\* ] ?]? : expr { expr }

predDecl ::= pred name ?[? [ decl,\* ] ?]? block

expr ::= const ?|? qualName ?|? @name ?|? this ?|? unOp expr ?|? expr binOp expr ?|? expr arrowOp expr 
   ?|? expr [ expr,\* ] ?|? expr ?[? ! ?|? not ?]? compareOp expr ?|? expr ?(? => ?|? implies ?)? expr else expr 
   ?|? quant decl,\+ blockOrBar ?|? ( expr ) ?|? block ?|? { decl,\+ blockOrBar } ?|? expr'

const ::= none ?|? univ ?|? iden

unOp ::= ! ?|? not ?|? no ?|? mult ?|? set ?|? ~ ?|? * ?|? ^ 
   ?|? eventually ?|? always ?|? after ?|? once ?|? historically ?|? previous

binOp ::= || ?|? or ?|? && ?|? and ?|? <=> ?|? iff ?|? => ?|? implies ?|? & ?|? + ?|? - ?|? ++ ?|? <: ?|? :> ?|? . 
   ?|? until ?|? release ?|? since ?|? trigger

arrowOp ::= ?[? mult ?|? set ?]? -> ?[? mult ?|? set ?]?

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
