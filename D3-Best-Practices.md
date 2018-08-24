This document describes D3 concepts and developing best practices,

## The D3 Model

D3 works with arrays of data and DOM elements. It performs "data binding" by associating the data array with the DOM element array, letting you specify how that the data transforms a visual aspect of its associated DOM element(s).  of the DOM elements. If you change the data, D3 will apply the transform.

* The basic operations are selecting groups of DOM elements, binding the data array to them, and then transforming their appearance. D3 then uses a hidden update loop to handle additions, deletions, and updates to the data.

* The basic data structure is the D3.Selection class, which represents a group of DOM elements. Basic D3 programming is managing various kinds of Selections under different operational contexts.

* A nuance of D3.Selection is that Selection.select() and D3.select() work differently. This also applies to Selection.selectAll() and D3.selectAll(). Generally, you use D3.select/selectAll for the initial capture of DOM elements, and then Selection.select/selectAll to manage selection sets.

## Understanding D3

D3 is difficult to understand because it emphasizes brevity in expression over being explicit about what is happening. You have to memorize the D3 commands and their undeclared side effects. Conceptually D3 is simple, but the D3 documentation does not make any of this easy to discern. This is perhaps why most D3 documentation and tutorials treat D3 programming like learning "magic recipes" to be repeated rather than tech the principles that make it work.

So far, I think there are several keys to understanding how D3 works:

* It is the D3.Selection class, not the D3 class, that provides the structure of D3 programming. 

* Each D3.Selection method returns one of three kinds of selection object: a NEW selection object, a MODIFIED NEW selection object, or the UNCHANGED CURRENT selection object. Since D3 examples typically use chaining calls, knowing what each Selection method actually returns is critically important. The convention D3 uses to overcome this is its indentation rule of "2 spaces for methods that return new selections, 4 spaces for methods that return the current selections". You still need to KNOW which methods do what.

* Writing D3 code requires a mindset akin to writing self-modifying code. The DOM element structure is actively modified, expanded, and added-to by DOM transformation methods like Selection.append() and Selection.insert(). This modifies the DOM and the current selection. Because the various Selection methods return different Selection types made from different starting Selection sets, this quickly becomes dizzying as you trace through the code and try to remember what it does.

* D3 uses a behind-the-scenes animation loop that scans the data array for additions and removals, which are provided as a Selection object through `enter()` and `exit()`. These are hooks used for additional DOM element setup and cleanup. The update loop is *implicit* in D3 version 4, and is established when you first create a Selection and bind data to it. There is also a hybrid update called `merge()` that is used when adding new elements AND updating them immediately.

## D3 and D3.Selection Methods (WIP)
```
// D3
SelNew      select (selector)  - return first match in root doc
SelNew      selectAll (selector) - return all matches in root doc

// Selection
SelModNew   select (subSelector) - return first match in current sel
SelModNew	selectAll (subSelector) - return all match in current sel

// selection modifiers 
SelModNew   filter (match) - return matching elements selection

SelCurrent  data (value, key) - 
			datum (value)

			enter () - return selection set of new data nodes
			exit () - return selection set of removed data nodes
			merge (selection$$1) 

SelModNew   append (name) - 
SelModNew   insert (name, before)
SelModNew   remove ()
SelModNew   order ()
SelModNew   sort (compare)

SelCurrent  call (f,args) - invoke func once per element with passed vars
SelCurrent  each (f) - execute arbitrary code for each

			nodes ()
			node ()
			size ()

			empty ()

SelCurrent  attr (name, value)
SelCurrent	style (name, value, priority)
SelCurrent	property (name, value)
SelCurrent	classed (name, value) - assign/unassign class 
SelCurrent	text (value)
SelCurrent	html (value)

SelCurrent	transition (name)

SelCurrent  raise ()
SelCurrent  lower ()

			clone (deep)

			on (typename, value, capture)
			dispatch (type, params)

			interrupt (name)

```

