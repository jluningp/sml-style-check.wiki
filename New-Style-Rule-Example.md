### Boolean Blindness

A common style problem we see in students' code revolves around when to use if...then...else expressions and when to use case expressions. Students, who are usually very comfortable with languages that don't have case expressions/statements, will use if...then...else even when a case expression would do the job better. A classic example of this is that, when casing on the value of an option, students will write

```
if opt = NONE 
then <none case>
else let 
        val SOME y = opt 
     in
        <some case>
     end
```

rather than

```
case opt of 
    NONE => <none case>
  | SOME y => <some case>
```

This is not only a case of [boolean blindness](https://existentialtype.wordpress.com/2011/03/15/boolean-blindness/) in the worst way, since it'll give you non-exhaustive binding warnings everywhere, but it also causes students to run into confusing type errors when their options don't contain equality types. We'd like to be able to write a style rule against this. 

### Making a Rule

We'll first create a file `checkers/if_option.sml`. In that file, we'll define our three values necessary for a style rule. 

The difficult one here is `check`. 

To determine how to check if an AST looks like a use of `if x = NONE then ...`, we'll first try out some examples in the REPL. We'll use a test file that looks like this:

```
val x = if NONE = NONE then 0 else 1
fun f y = if y = NONE then 0 
          else let val SOME x = y in x end 
```
 
The parser is exposed by `sources.cm`, so we can load the style checker and easily parse the file to look at the AST. 

```
$ sml -m sources.cm
Standard ML of New Jersey v110.82 [built: Wed Dec 13 23:38:01 2017]
[scanning sources.cm]
[New bindings added.]
- Control.Print.printDepth := 100;
val it = () : unit'
- Parse.parseFile "tests/if_none.sml";
...
```

The thing we're really looking for here is if the test portion of the `if` contains `= NONE`, so we can isolate the test portion of the two if expressions in this AST, and find what they look like. It turns out that they parse almost identically, as a FlatAppExp, so we can just hard code that into our check. This gives us code like so:

```
   fun is_sym sym item =
       case item of
           MarkExp (exp, _) => is_sym sym exp
         | SeqExp [exp] => is_sym sym exp
         | VarExp [s] => Symbol.name s = sym
         | _ => false

   fun find_option_check exp =	
       case exp of
           FlatAppExp [f1, f2, f3] => is_sym "=" (#item f2) andalso is_sym "NONE" (#item f3)
         | _ => false

   fun check exp =
       case exp	of
           IfExp {thenCase, elseCase, test} => if find_option_check test
                                               then [(exp, NONE)]
                                               else []
         | _ => []
```

Then we can add our warning and hint messsages:

```
   val warning = "checked for NONE using if"
   val hint = "use case instead"
```

The full structure for this can be found in `checkers/if_option.sml`. 

### Adding the Rule to the Checker 

Now we can add this file to the `sources.cm` and to the rules list. 

```
sources.cm:
  ...
  (* Add extra rules here *)
  checkers/if_option.sml
```

```
main/style.sml
...
  (* To add more style rules, add structures to checker.sml/checker.sig
   * and then add them to the list here *)
  val checkers = [...,
	         (IfOption.check, IfOption.warning, IfOption.hint)]
```

### Trying It Out

Now, we can run it! 

```
$ sml -m sources.cm
Standard ML of New Jersey v110.82 [built: Wed Dec 13 23:38:01 2017]
[scanning sources.cm]
[New bindings added.]
- Style.check_style "tests/if_option.sml";
tests/if_option.sml:1.6-38 Style: checked for NONE using if
   expression: if NONE = NONE
               then 0
               else 1
   hint: use case instead
tests/if_option.sml:2.11-3.43 Style: checked for NONE using if
   expression: if y = NONE
               then 0
               else let
                  val SOME x = y
                in
                  x
                end
   hint: use case instead
val it = () : unit
```

It prints a little strangely, but I'll get around to using the correct pretty printer soon. 