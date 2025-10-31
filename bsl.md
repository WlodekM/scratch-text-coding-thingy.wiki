bsl (backslash script) is a programming language made by me :3 for making backslash projects

it is inspired by c like programming languages such as javascript, javascript and javascript

# the super awesome bsl tutorial

## basics

### including

in backslash every* block needs to be included first

the format for including blocks looks like this

```c
#include <"INCLUDETYPE" "PATH/URL">
```

example:

```c
#include <"blocks/js" "tw-blocks/blocks_vertical/control.js">
```
this will include the control category from turbowarp

#### base.js

but what if you dont want to include every single category from scratch? thats why i made base.js!

just add this to your code

```c
#include <"blocks/js" "base.js">
```

and all scratch blocks will be included in your code

### hats

hat blocks are the start of execution in scratch, blocks like `when greenflag clicked`, `when i receive [v event]` and such

the sytax for them looks like this:

```c
event_whenflagclicked() {
    // ...
}
```

but what if you dont want to type all that for just a simple `when greenflag clicked`? for that you have `gf {}` and `start {}`, pick whichever you like the most

instead of doing all that just add this

```js
gf {
    // ...
}
```

### reporters

reporters are the basic, everyday blocks, like `move (steps) steps`

the syntax for them is like calling a function in most programming languages

```js
OPCODE(ARG1, ARG2, ...)
```

for example:

```c
motion_gotoxy(5, 5)
```

opcodes are usually similar to the block's name in the editor but they can be different, that's why i recommend using the [bsl VSCode extension](https://github.com/WlodekM/backslash-ext)

### branch blocks

branch blocks (eg. if, ifelse) are like reporters but they also have branch inputs that you can put blocks in

the syntax is also fairly simple

```js
OPCODE(ARG1, ARG2, ...) {
    // ...
}
```

for example:

```js
control_if(true) {
    // ...
}
```

if there are more branches just add them after

example:

```js
control_if_else(false) {
    // ...
} {
    // ...
}
```

### variables

variables are declared using the `var` keyword and by default are local (only for the sprite running the code), to make global variables use `global var` instead of `var`

example

```js
var a = 0
```

use vars by uh using their name, its literally like every programming language ever

```js
looks_say(a)
```

### lists

```cpp
list list_name = {
    1,
    "word",
}
list other_list = { 1 2 3 4 } // commas arent required

gf {
list_name::push("new thing")
looks_say(list_name::length) // 3
looks_say(data_itemoflist(3, "list_name")) // uh yeah i havent yet made syntax for this whoops :P
}
```
### operators

you can use all of the basic operators from scratch via their javascript counterpart.

eg. instead of `operator_equals(a, b)` you can just `a == b` or instead of `operator_not(a)` you can just `!a`

## advanced stuff

### custom blocks

to make a custom block do this

```
fn blockNameHere(arg1, arg2, etc) {
    // looks_say(arg1 + arg2) or something
}
```

use it like a reporter

you can also make warp (run without screen refresh) blocks

```
warp fn nyooom() {

}
```

