# Getting Started
First install and run the language. If you haven't already, look at the
`README` or main wiki page.

I recommend having prior knowledge with programming before learning T2L.

## File types
There are 3 file types:
`.t2lc` files are files that are run, `.t2lm` files are files that are
imported, `.t2ll` files are library files (not supported yet),
and `.t2lh` are header-like files for Java modules (also not supported yet.)

## Basics
T2L is a dynamically typed language. It is possible to use statically
typed java classes inside T2L using the `java` module. More about that later.

Each statement ends with a `;` like in most languages. The syntax is
similar to javascript, but there are some major differences.

```
print("Hello World");
```

This prints "Hello World" to the console. Numbers also work as one
would think.

```
print(4);
```

T2L internally maps all numbers to java `double`s, so the following
code is valid:

```
print(-3.8371);
```

Comments are started with a `#` and continue to the end of the line.
```
# Comment
```

Variables can be used as well. You don't need to initialize variables.
Variables can be used in most contexts.

```
foo = "bar";
print(bar);
```

Boolean values are supported. They can be used to compare with most
variables.

```
foo = 5;
print(foo == 5);
```

Boolean values internally map to `0` for false and `1` for true.

Most comparison signs work in T2L. The following are most of the
operators that T2L supports:

```
== (equal)
<  (less than)
>  (greater than)
<= (less than or equal)
>= (greater than or equal)
!= (not equals)
&& (and)
|| (or)
+  (addition)
-  (subtract)
*  (multiply)
/  (divide)
%  (mod)
^  (power)
```

Strings can be concatenated with the `+` operator.

```
print("H" + "i");
```

If statements are also supported. They allow all objects and expressions as the
conditional.

```
if 4 == 4 {
    print("True");
}
```

Indents are not required, but recommended.

Lists and dictionaries are supported.
```
list = ["one", 2];
dict = {"key": "value", "key2": 10};
```
Using mismatched types in either lists or dictionaries
will not throw an error.

Indexes can be used to get items from both lists and dictionaries.
Consider the following using the same variables as above.
```
print(list[0]);
print(dict["key2"]);

list[1] = 3;
dict["Newkey"] = "hi";
```

Setting values work like getting them. Dictionaries can be added to, but
to add to a list the `add` method is used.

```
list.add(123);
```

Looping over a list with a `for` loop is supported.
```
for i in list {
    print(i);
}
```

The iterable can be any number, string, or object with the `iter` method.
Note that number and string `for` loops can be expensive.

```
for i in 10000000 { # Very expensive.
    print(i);
}

for letter in "Hello" {
    print(letter);
}
```

T2L internally iterates over the number and string to generate a list of values.
That list is then iterated over like normal lists. The example above will take a
few seconds to generate the list 10000000 items long, and then it will iterate
over that list.

## Advanced

Functions are also supported. Use the `func` keyword to create them.

```
func foo {
    print("Hello");
}
```

Then you can call the function like a `print` statement.

```
foo();
```

Functions can accept parameters. All parameters are separated by a colon
and wrapped inside quotes.

```
func args_func "arg1", "arg2" {
    print(arg1 + arg2);
}

foo(3, 4);
```

Functions can return values as well.

```
func args_func "arg1", "arg2" {
    return arg1 + arg2;
}

print(foo(3, 4));
```

Classes are defined with the `class` operator

```
class foo {

}
```

Properties, functions, and other classes can go inside the declaration.
The `this` variable is defined inside all methods by default

```
class foo {
    x = 4;
    
    func f "arg" {
        this.x = arg;
        return arg * 5;
    }
    
    class insider {
        y = 5;
    }
}
```

The `new` operator is used to instantiate classes.

```
print(new foo());
```

The `init` method is called on instantiation.

```
class foo {
    x = 4;
    
    func init {
        print("init");
    }
    
    func f "arg" {
        this.x = arg;
        return arg * 5;
    }
    
    class insider {
        y = 5;
    }
}

print(new foo());
```

You can leave properties undefined if you wish. They are automatically set to
`null`.

```
class hi {
    foo;
}

print(new hi().foo);
```

Importing is an essential part of programming. For T2L, the `import` statement is
used. It looks at the default search paths, current directory, and an optional
path set by the VM args (`-p`). Using `.` it is possible to get files from
inside directories.

```
import path.to.file;
file.test();
```

The filename without the extension becomes the module object. All variables,
functions, and classes are put into the module.

## Internals

Every object is internally a `T2LObject` or one of its subclasses. All code is ran
on an `Executor`. Any function, classe, loop, if creates an `Executor` to run
the code inside. Almost all internal functions are passed an `Executor`.

## Default Library

There are currently no files that are in the default library (except `core.t2l`, but
that is being deleted soon.) All builtin modules are defined by the VM.

### `java` library

To import, use:

```
import java;
```

`java.from`: Returns a wrapper for a java object.

fqn, string: A fully qualified name of a class.

args, objects: All other arguments are used as constructor args.

Example:
```
obj = java.from("io.github.kinderhead.T2L.execution.builtins.TestObj", "argument");
```

`java.asJava`: Returns a wrapper for the internal `T2LObject`.
See [T2LObject](https://github.com/hexadecimal-chocolate/T2L-Java/blob/master/TVM/src/main/java/io/github/kinderhead/T2L/execution/T2LObject.java)
for api information

obj, object: The object to wrap.

Example:
```
obj = java.asJava("Hi");
print(obj.clone()); # See API reference
```

More information can be found in the source code.

### `system` library

`system.getExecutor`: Gets the current executor for the scope.

Example:
```
print(system.getExecutor());
```

More information can be found in the source code.
