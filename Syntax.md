# Syntax

In mini_template, tags are surrounded by curly brackets.

## Access a variable
Variables can get accessed by their identifier. Identifiers have to start with a lowercase ASCII letter.
```
{foo}
```

### New with Version 0.2.0
To access a property of `foo`, you append a `.` followed by the property name.
```
{foo.bar}
```

mini_template also supports dynamic access to fields. `foo` will be searched for a property with the name stored in `bar`.
```
{foo[bar]}
```

This syntax is only valid if the `dynamic_global_access` flag is enabled. This example will look for a variable with the name stored in `foo`.
```
{[foo]}
```
## Modifier
Modifiers allow you to run additional logic inside your templates.
```
Original : {foo}
Lowercase: {foo|lower}
Uppercase: {foo|upper}
```

You can give additional parameters by separating them with colons `:`.
```
{foo|replace:"H":"h"}
```

## Assign
The syntax for assigning a value is similar to reading it.
```
{foo = "new value of foo"}
```

## Conditional branching
```
{if bar == "foo"}
    {"foobar"}
{else}
    {bar}
{endif}
```

## Loop
```
{i = 0}
{while i < 10}
    {i}
    {i = i|add:1}
{endwhile}
```