The Power Puter is an incredibly powerful, advanced node that allows you to evaluate python-like expressions and return primitives or instances through its output.

It was originally created to coalesce several other individual nodes across various node packs to allow for string concatenation or simple math expressions and morphed into a full blown 'puter capable of lookups, comparison, decision trees, formatting, list comprehension, and more.

## Concepts & Notes

### Dynamic output type(s)

The Power Puter node consists of an fancy `outputs` widget to choose the number of outputs and their type. Each output can be `STRING`, `INT`, `FLOAT` or `BOOL` _in the workflow_ to more easily connect to other nodes of that type and each of these types will coerce the corresponding value from the code input to this type _(or raise an error if incompatible)._ Additionally, you can select a wildcard/any type of `*` which should allow it to be connected to anything and it will return the type exactly as specified in your `code`; whether one of the above primitive types, or forwarding an input value, etc.

### Multiple Outputs

The _fancy_ part of the outputs widget is adding/selecting more than one output. If adding more than one output, then the value from the code input _must_ be `tuple` where each item corresponds to the output. For instance, outputs `STRING, INT, FLOAT` should have a return type like: `return ('foo', 3, 4.2)`.

Note: If only one output is selected, then the output value will be the return type as-is, even if it's a tuple.


### The `code` box

The Power Puter node's code box allows you to write python-_like_ code to be evaluated and returned.
* The return value will be the last returned value of the code block, or from an explicit `return` statement.
* The code box allows for only explicit types to be instantiated and "naked" calls to be made.
* Once an instance is available, most attributes and calls are available to be made off it.
* If there are multiple outputs, the return value must be a tuple where each item corresponds to the output.

### Inputs

The inputs of the Power Puter, hardcoded as `a, b, c... x, y, z` can have the values fed into it available for use as those named variables. _(Note, renaming an input does not change the variable name available in the code)._ In addition to the value available, we can look up the connected node.

### Available Functions

There's a controlled list of functions available for your code that forward to built-in or naked function calls.

#### Built-ins

| Fn Name | Equivalent | Cacheable | Description |
| --- | --- | --- |  --- |
| `round` | `round` | ✅ | Rounds an input number. A second argument can provide the precision. |
| `ceil` | `math.ceil` | ✅ | Rounds an input number up. |
| `floor` | `math.floor` | ✅ | Rounds an input number down. |
| `sqrt` | `math.sqrt` | ✅ | Returns the square root. |
| `min` | `min` | ✅ | Returns the smallest of multiple inputs. |
| `max` | `max` | ✅ | Returns the largest of multiple inputs. |
| `random_int` | `random.randint` | ❌ | Returns a random integer between two provided numbers, inclusive. |
| `random_choice` | `random.choice` | ❌ | Returns a random element from a provided list. |
| `re` | `re.compile` | ✅ | Compiles a regular expression pattern into a regex object. |
| `len` | `len` | ✅ | Returns the length of the input. |
| `int` | `int` | ✅ | Returns an integer cast from the input. |
| `float` | `float` | ✅ | Returns a float cast from the input. |
| `str` | `str` | ✅ | Returns a string cast from the input. |
| `bool` | `bool` | ✅ | Returns a boolean cast from the input. |
| `list` | `list` | ✅ | Returns a list cast from the input. |
| `tuple` | `tuple` | ✅ | Returns a tuple cast from the input. |
| `print` | `print` | ✅ | Prints the input to the terminal. |
| `purge_vram` | _none_ | ✅ | Calls `gc.collect()`, `torch.cuda.empty_cache()` _(when cuda is available)_, `torch.cuda.ipc_collect()` _(when cuda is available)_, and when the `purge_models` is not `False` calls `comfy.model_management.unload_all_models()` and `comfy.model_management.soft_empty_cache()`.  |
| `input_node` | _none_ | ✅ | Returns the node data (`dict`) for a connected node as found in the current prompt data. <br>Input is the input name, such as `'a'` or `'b'` etc. |
| `node` | _none_ | ❌ | Returns a the node data (`dict`) found in the current prompt data. <br>Input can be a node id (`int`) a node title (`str`) or a regular expression object to match against a node title (use `re(r'^My Title.*')` |
| `nodes` | _none_ | ❌ | Returns a list of node data (`dict`) of nodes found in the current prompt data. <br>Input can be a node id (`int`) a node title (`str`) or a regular expression object to match against a node title (use `re(r'^My Title.*')` |
| `batch` | _none_ | ✅ | Creates a single batched IMAGE or LATENT from args. Can be called with many args so long as all are IMAGE or LATENT. |

#### For Power Lora Loader

When you have a reference to a Power Lora Loader node (from a `node_input`, `node` or `nodes` call above) you also have these handier functions available:

| Fn Name | Description |
| --- | --- |
| `loras()` | Returns a list of the lora data for _enabled_ loras on the node. |
| `triggers(max_each=1)` | Returns a list of the trigger words for all _enabled_ loras on the node.<br> Set _max_each_ optionally to return more words per enabled lora (defaults to 1) |



#### ⚠️ Cacheability

You'll notice emoji's above in a "Cachable" column. Using a method marked with ❌ there means the Power Puter won't ever cache the result, as the operation is either random or depends on looking up a node that the Power Puter cannot determine if it's been changed or not. Because of this, the Power Puter will _always run_. This is fine if the Power Puter is used with trivial or fast nodes downstream; however these functions should be avoided if it's upstream from KSamplers, etc. _There are more verbose workarounds to each above._


## Simple usage

A the core, the Power Puter can evaluate simple math expressions, or concatenate strings.
![Screenshot 2025-06-05 231520](https://github.com/user-attachments/assets/a51b8938-25a6-4b97-ae19-d73f37ce31bc)

![Screenshot 2025-06-05 231601](https://github.com/user-attachments/assets/938f0519-6934-44a7-af83-2d3760200f7a)

You can also use f-string for formatted string:
![Screenshot 2025-06-05 231628](https://github.com/user-attachments/assets/d2a578c7-1990-4587-b721-3875d937f036)


## Intermediate Usage

You can also handle complex types. For instance, you _could_ use this to return the width or height of an image _(though, there are dedicated nodes for that as well)_:

![Screenshot 2025-06-05 231842](https://github.com/user-attachments/assets/1f2cea0c-e159-4460-806a-bc0dea10eb6c)

You can even re-create (and enhance) "Get Image Size" nodes, etc with **multiple outputs**:

![Screenshot 2025-06-05 232223](https://github.com/user-attachments/assets/0f59fd71-514c-454a-9587-9d93141ad262)


## Advanced Usage

You can grab data from a connected node as well and get its inputs, data, class_type, id, etc. And, when it's a special node noted above, like Power Lora Loader, there's the ability to do even more.

For instance, here's an example grabbing all the enabled lora inputs from a connected Power Lora Loader, and outputting the data as a `<lora:...>` notation used in prompting:

![Screenshot 2025-06-05 233252](https://github.com/user-attachments/assets/ae9207b4-92db-4263-8296-9df699babe8d)


And here's one using the special `triggers()` function, which looks up the trigger words in the enabled loras.

![Screenshot 2025-06-05 233413](https://github.com/user-attachments/assets/0096898d-1558-4d94-92e0-efe608a3deac)


## And more

The possibilities are pretty limitless now. You could recreate switch nodes, lookup widgets across the prompt, grab values, gate data, etc.