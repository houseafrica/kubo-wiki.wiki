This document contains the coding guidelines for the Project Kubo. It contains four major sections:

* [Style Guidelines](#style-guidelines), on how to organize your source code.
* [Development Workflow](#dev-workflow) discusses how our workflow has changed now that Mono is hosted on GitHub.
* [Source Code Control](#source-control) details our source code control methods.
* [Best Practices](#best-practices), used in the project.

Style Guidelines
================
In order to keep the code consistent, please use the following conventions. From here on `good’ and `bad’ are used to attribute things that would make the coding style match, or not match. It is not a judgment call on your coding abilities, but more of a style and look call. Please try to follow these guidelines to ensure prettiness.

You may also wish to read the [this guide](https://isobar-us.github.io/code-standards/) as well, however the guidelines below take precedent for Project Kubo if there is a conflict.

Indentation
-----------
Use tabs (and configure your IDE to show a size of 8 spaces for them) for writing your code (hopefully we can keep this consistent). If you are modifying someone else's code, try to keep the coding style similar.

Since we are using 8-space tabs, you might want to consider the Linus Torvalds trick to reduce code nesting. Many times in a loop, you will find yourself doing a test, and if the test is true, you will nest. Many times this can be changed. Example:

``` php
for (i = 0; i < 10; i++) {
    if (something (i)) {
        do_more ();
    }
}
```

This takes precious space, instead write it like this:

``` php
for (i = 0; i < 10; i++) {
    if (!something (i))
        continue;
    do_more ();
}
```
Switch statements have the case at the same indentation as the switch:

``` php
switch (x) {
case 'a':
    ...
case 'b':
    ...
}
```
Performance and Readability
---------------------------

It is more important to be correct than to be fast.

It is more important to be maintainable than to be fast.

Fast code that is difficult to maintain is likely going to be looked down upon.


Where to put spaces
-------------------
Do not put a space after the opening parenthesis and the closing one, ie:

good:

``` php
method(a);
array[10];
```

bad:

``` php
method ( a );
array[ 10 ];
```

Do not put a space between the generic types, ie:

good:

``` ts
let list = new List<int> ();
```

bad:

``` ts
var list = new List <int> ();
```

Where to put braces
-------------------

Inside a code block, put the opening brace on the same line as the statement:

good:

``` php
if (a) {
    code();
    code();
}
```

bad:

``` php
if (a)
{
    code();
    code();
}
```