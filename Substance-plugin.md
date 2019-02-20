### Introduction

This page defines the interface between the Penrose runtime and an external plugin that can instantiate a Substance program.

### For Substance-writers: how to use a plugin

Add `plugin "name"` as one line at the top of Style.

### For domain implementers: how to add a plugin

Register the plugin in `Plugins` by adding an entry with the plugin name and a command to run to invoke the plugin. Recompile Penrose.

Currently plugins live in `src/plugins`, each in its own directory. Compile your plugin if needed.

Plugins read from `Sub-user.sub` in their own directory and write to `Sub-instantiated.sub` in their own directory.

We send the plugin a JSON representation of the Substance program via the file path above, then expect a Substance program back in the file path above.

### Plugin design pattern

Instantiate all objects, then make sure the objects satisfy the constraints, keeping some state along the way.

### Assumptions

* Plugin writer can refer to the Element program for the types of predicates and functions
* Plugin writer never has to deal with nested expressions (Substance compiler handles naming intermediate expressions)
* Plugin writer gets the binds, but it's only bound to one thing
* Convention that first arg for predicates is the name, then args
* Convention that first arg for functions is the bound name, then function name and args

### Example of what's sent to a plugin

Substance program:
```
Set A
Set B
IsSubset(A,B)

Set C
C := Union(A, B)

Point p
PointIn(C, p)
C := AddPoint(p, C)

AutoLabel All
```

Substance AST: 
```
[ Decl (TConstr "Set" []) (VarConst "A")
, Decl (TConstr "Set" []) (VarConst "B")
, ApplyP
    PredicateConst
    "IsSubset"
    [ PE (VarE (VarConst "A")) , PE (VarE (VarConst "B")) ]
, Decl (TConstr "Set" []) (VarConst "C")
, Bind
    (VarConst "C")
    (ApplyFunc "Union" [ VarE (VarConst "A") , VarE (VarConst "B") ])
, Decl (TConstr "Point" []) (VarConst "p")
, ApplyP
    PredicateConst
    "PointIn"
    [ PE (VarE (VarConst "C")) , PE (VarE (VarConst "p")) ]
, Bind
    (VarConst "C")
    (ApplyFunc
       "AddPoint" [ VarE (VarConst "p") , VarE (VarConst "C") ])
, AutoLabel Default
]
```

JSON schema that's sent to plugin:

```
{ 
  objects :
    [  0: ["Set", "A"]
       1: ["Set", "B"]
       2: ["Set", "C"]
       3: ["Point", "p"]
    ]

  constraints : 
    { predicates: 
      [ 0: ["IsSubset", "A", "B"],
	1: ["PointIn", "C", "p"]
      ],

      functions: 
      [ 0: ["C", "Union", "A", "B"],
	1: ["C", "AddPoint", "p", "C"]
      ]
    }
}
```

### Questions

What to do about subtyping?