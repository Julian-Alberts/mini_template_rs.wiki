Modifiers allow you to execute additional logic inside your template. By default, no modifiers are registered. You can either register the modifiers you need or use the default list.

# Executing a modifier
Modifiers always have to be called on a variable. Parameters for modifiers can either be variables or literals. If needed, you can also chain multiple modifiers.
```
{foo|modifier:bar:"foobar"|modifier2}
```

# Default modifiers
**slice**

The slice modifier returns a section of a string.

Parameters:
|name|description|type|required|
|-|-|-|-|
|start|The first char of the slice|usize|true|
|length|The length of the slice|usize|true|

**match**

Match returns the matched part of a string.

Requires:
* feature: regex

Parameters:
|name|description|type|required|
|-|-|-|-|
|regex|The regex pattern to match|String|true|
|group|The length of the slice|usize|false|

**replace**
Replace a string inside another string

Parameters:
|name|description|type|required|
|-|-|-|-|
|from|The string to be replaced|String|true|
|to|The replacement|String|true|
|count|How often should `from` be replaced a most. If no value is given, every occurrence will be repalced|usize|false|

**len**
`len` returns the size of an object.

Requires:
* version: >0.2.0

Parameters:
|name|description|type|required|
|-|-|-|-|

**replace_regex**
Replace a match inside of a string

Requires:
* feature: regex

Parameters:
|name|description|type|required|
|-|-|-|-|
|regex|The regex pattern to match|String|true|
|to|The replacement|String|true|
|count|How often should `from` be replaced a most. If no value is given, every occurrence will be repalced|usize|false|

# Write your modifiers
mini_template only ships with a few modifiers. Adding your modifier is easy.

## Using mini_template::macros::fn_as_modifier
`fn_as_modifier` allows you to register an existing function as a modifier. The function signature must match the original one.
```rust
fn_as_modifier!(fn add(a: f64, b: f64) -> f64 => f64::add);
```

## Using mini_template::macros::create_modifier
When you want to convert a function into a modifier, you can use `crate_modifier.`

```rust
#[mini_template::macros::create_modifier]
fn is_even(num: usize) -> bool {
    num % 2 == 0
}
```

If your modifier can fail, you must a result of type `Result<_, String>`.
Before 0.2, you must add `returns_result = true`.
```rust
#[mini_template::macros::create_modifier(returns_result = true)]
fn parse(s: &str) -> Result<usize, String> {
    match s.parse::<usize>() {
        Ok(s) => Ok(s),
        Err(_) => Err(format!("Can not convert \"{}\" to usize", s))
    }
}
```

Sometimes you might want to keep your function with its original name. You can achieve this by adding the `modifier_ident` argument.
```rust
fn main() {
    assert!(is_even(12));
    assert!(is_even_modifier(&Value::Number(12.0), &Vec::default()))
}

#[mini_template::macros::create_modifier(modifier_ident = "is_even_modifier")]
fn is_even(num: usize) -> bool {
    num % 2 == 0
}
```

## Creating modifiers without macros

If you want to, you can create new macros without any macros. This means that you have to convert to the corresponding types yourself.
Internally all macros have the following function signature. 
```rust
fn my_macro(value: &mini_template::value::Value, attributes: Vec<&mini_template::value::Value>) -> mini_template::modifier::error::Result<Value> {
    ...
}
```
Value contains the value before the pipe.
The attributes list contains the colon-separated value list.