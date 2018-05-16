This document covers my work progress through my working on Penrose thorough summer 2018.

### What I did so far?
* Wrote a visual spec for the linear algebra domain
* Added new shapes and visualisation options to the system (Issues 63, 64, 66)
* Wrote DSLL program for describing the set theory domain (book...)
* Wrote a DSLL parser
* Wrote a new substance Parser and integrated it to the system

### The DSLL Parser
The DSLL parser currently parse a DSLL program which describe a specific domain and translate it to an AST representation with strings. Currently, the DSLL parser is not integrated to the system and in order to run it you should simply run: <br/> `ghc Dsll.hs; ./Dsll inputDsll outputFile`


### The new Substance Parser - Parity Check
I wrote a new substance parser which parse the substance core language grammar.
Running the system with the new parser is exactly the same as it was before

**Parity Check:**

|Program        | Old Substance  | New Substance |
| ------------- | -------------  | ------------- |
|`./runpenrose snap sub/tree.sub sty/venn.sty`               | <img src="assets/Examples-098cd.png" width=300px>   | <img width=300px alt="image" src="https://user-images.githubusercontent.com/19957447/40058509-56012b3a-581f-11e8-98da-1a0eda088c8d.png">|
| `./runpenrose snap sub/tree.sub sty/tree.sty` | <img src="assets/Examples-ef85b.png" width=300px>| <img width="141" alt="image" src="https://user-images.githubusercontent.com/19957447/40058630-bad5e7e4-581f-11e8-99ab-c8bcf4e37fe1.png">|
| `./runpenrose snap sub/continuousmap.sub sty/continuousmap.sty` | <img src="assets/Examples-266ff.png" width=300px>| <img width= 300px alt="image" src="https://user-images.githubusercontent.com/19957447/40058764-267b1fdc-5820-11e8-989d-a2bf9705a66b.png">|
| `./runpenrose snap sub/surjection_computed.sub sty/surjection_computed.sty` | <img src="assets/surjection.png" width=300px> | <img width= 300px alt="image" src="https://user-images.githubusercontent.com/19957447/40058869-7efc720a-5820-11e8-9aa1-295c95e3367d.png">|
| `./runpenrose snap sub/cart-test.sub sty/cart-test-pt.sty` | <img src="assets/Examples-8b931.png" width=300px>|<img width=300px alt="image" src="https://user-images.githubusercontent.com/19957447/40121754-4e5d423e-58f0-11e8-874a-894bb6ac9161.png">|
| `./runpenrose snap sub/cart-test-pt.sub sty/cart-test-pt.sty` | <img src="https://i.imgur.com/X9CvAod.png" width=250px>|<img width= 250px alt="image" src="https://user-images.githubusercontent.com/19957447/40121982-ccce590a-58f0-11e8-8145-3c74eb363ab1.png">|




**Known issues & important points:**
1. Currently, I don'y preform any semantic checking for the programs and as a result, It parse any program that is legal by its grammar.
2. We do not have any syntactic sugars and the syntax is a little bit different from the old syntax, for example, `continuousmap.sub` syntax was:
```
Set A
Set B
Set R1
Set R2
Subset A R1
Subset B R2
NoIntersect R1 R2
f: A -> B
Set U
Subset U B
Set V
Subset V A
```

and now the syntax is:

```
Set A
Set B
Set R1
Set R2
Subset(A,R1)
Subset(B,R2)
NoIntersect(R1,R2)
Map(A,B) f
Set U
Subset(U,B)
Set V
Subset(V,A)
```

3. Currently, the system **does not handle operation** we support only constructors and predicates (All of our examples does not have operations)

4. The new grammar does not support substance definitions and FOL operations, so we don't support programs like this:
```f: A -> B
Set A 
Set B
Definition Surjection(Map f, Set X, Set Y):
    forall y : Y | exists x : X | f(x) = y
Surjection(f, A, B)
```

5. There is still problem with the last example which I couldn't figure out yet