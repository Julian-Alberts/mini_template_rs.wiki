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

Match returns the matched part of a string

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

