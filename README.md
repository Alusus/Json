# Json

[[عربي]](README.ar.md)

A JSON library for Alusus Language. It supports reading and extracting information from JSON, serializing
objects to JSON, and parsing JSON directly into typed objects.

## Adding to the Project

You can add it to the project using APM:

```
import "Apm";
Apm.importPackage("Alusus/Json@0.3");
```

## Example

```
import "Srl/Console.alusus"
import "Apm";
Apm.importPackage("Alusus/Json@0.3");

use Srl
func start {
    // define a variable with type Json to hold the information we want.
    var obj: Json = "{\n\t\"id\": 1,\n\t\"classes\": [\"c1\", \"c2\", \"c3\"],\n\t\"passed\": true\n}"

    // get the value stored under the key `id` as integer variable.
    var id: int = obj("id");
    Console.print("id is %d\n", id);

    // check if the value stored under the key `classes` is an array.
    var classesObj: Json = obj("classes");
    if (classesObj.isArray()) {
        Console.print("Array\n");
    }
    else {
        Console.print("Not array\n");
    }

    // get the value stored under the key `passed` as boolean variable
    var passed: Bool = obj("passed");
    // check if the student passed the exam or not.
    if (passed) {
        Console.print("passed\n");
    }
    else {
        Console.print("failed\n");
    }

}
start();
```

## Json class

### Member Variables

```
class Json {
    def keys: Array[String];
    def values: Array[Json];
    def rawValue: String;
}
```

`keys`: keys of the JSON if it's an object.

`values`: values of the JSON if it's an array or an object.

`rawValue`: raw value (unparsed) if the JSON is neither an object nor an array.

### Initialization

We can initialize this class using many methods:

```
handler this~init()
```
default initialization without parameters.

```
handler this~init(str: ptr[array[Char]])
```
initialization from an array of char.

```
handler this~init(json: ref[Json])
```
initialization from another object of the class, copy initialization.

### isObject

```
handler this.isObject(): Bool;
```
Checks if the JSON is an object.

### isArray

```
handler this.isArray(): Bool;
```
Checks if the JSON is an array or not.

### getLength

```
handler this.getLength(): Int;
```
Get the number of values in the JSON. This will return a positive number if the JSON is an object
or an array.

### getKey

```
handler this.getKey(index: Int): String;
```
Returns the key at at the specified index if the JSON is an object. Returns an empty string if
the JSON is not an object or the index is out of range.

### stringfy

```
func stringfy [T: type] (obj: ref[T]): String;
```

Converts a value to a JSON string. The value can be of any supported type (see
[Supported Types](#supported-types)):

```
Json.stringfy[Int](count)              // 5
Json.stringfy[String](name)            // "Ali"
Json.stringfy[Array[Int]](numbers)     // [1,2,3]
Json.stringfy[User](user)              // {"name":"Ali","age":30}
```

A class is written as a JSON object, with a key for each field. Any other type is written as its value alone,
with no key.

### parse

```
func parse [T: type] (obj: ref[T], str: CharsPtr);
func parse [T: type] (obj: ref[T], json: ref[Json]);
```

Reads JSON into an existing value. Like `stringfy`, the value can be of any supported type:

```
Json.parse[Int](count, "5");
Json.parse[Array[Int]](numbers, "[1,2,3]");
Json.parse[User](user, "{\"name\":\"Ali\",\"age\":30}");
```

The first takes the JSON as a string, the second takes a json object.

#### Missing Keys

A field whose key is missing from the JSON is set to its default value.

#### Memory

`parse` allocates `ref[T]` fields with `newObj[T]`, and you must free them yourself with
`freeObj[obj.field]` to avoid memory leaks.

Parsing into the same object again allocates new memory for its `ref[T]` fields without freeing the old
memory. Free those fields first.

### Supported Types

`stringfy` and `parse` support the following types, both as the type you pass them and as the type of a class's
field. `X` can be any of these types, so types can be nested to any depth, for example
`Map[String, Array[Nullable[Int]]]`.

* `String` and `CharsPtr`, written as a JSON string. A null `CharsPtr` is written as `null`.
* `Bool`, written as `true` or `false`.
* `Int` (`Int[32]`), `Int[64]`, `Float` (`Float[32]`), and `Float[64]`, written as a number.
* `Nullable[X]`, written as the value, or `null` when it's unset.
* `Array[X]`, written as a JSON array.
* `Map[String, X]`, written as a JSON object.
* Any class, including classes inside modules and template classes, written as a nested JSON object.
* `ref[X]` as a field's type, written as the value, or `null` when it's empty.
* `SRef[X]` and `URef[X]`, written as the value, or `null` when they're empty.
* `WRef[X]`, written as the value, or `null` when it's empty (`stringfy` only).

Any other type isn't supported, gives a build error (`SPPH1015`) that points at the unsupported type. This
includes:

* Number types other than the ones above, such as `Word`, `Char`, `ArchInt` and `Int[16]`.
* Maps whose key is not `String`, such as `Map[Int, X]`.
* Pointers other than `CharsPtr`, and fixed-size arrays (`array[T, n]`).
* `ref[X]` inside a container or `Nullable`, such as `Array[ref[X]]`.
* `URef[X]` inside a container or `Nullable`, since a unique reference can't be copied.
* `WRef[X]` in `parse`, since `WRef` never owns the object it points to.
* `CharsPtr` in `parse`. Use `String` instead.

Every unsupported type inside the type you pass is reported in the same build, at any depth. See
`Examples/type_errors.alusus` for an example of each.

### checkSerializable and checkDeserializable

```
function checkSerializable (varType: ref[Spp.Ast.Type], location: ref[Core.Ast.Node]): Bool;
function checkDeserializable (varType: ref[Spp.Ast.Type], location: ref[Core.Ast.Node]): Bool;
```

For code that runs at build time, such as a library that generates code using `stringfy` or `parse`. They check
whether `stringfy` (`checkSerializable`) or `parse` (`checkDeserializable`) supports a type, and report each
unsupported type inside it with a build error (`SPPH1015`) that points at the unsupported type. `location` is the
node the error points at when the problem is in the type itself. They return `false` if there was any problem.

## Reading values from a `Json` object directly

A `Json` value can be assigned directly to a `String`, `Bool`, `Int`, `Int[64]`, `Float`, or `Float[64]`
variable, or to a `Nullable` of any of them. An explicit cast such as `json("name")~cast[String]` works too.

```
def json: Json("{\"name\": \"Sarmed\", \"age\": null}");
var name: String = json("name");
var age: Nullable[Int] = json("age");
```

A JSON `null` gives a null `Nullable`. Assigned to a type that isn't `Nullable`, it gives `0`, `false`, or an
empty string, so use `Nullable` when you need to tell `null` apart from those values.

To read text, use `String` rather than `CharsPtr`. A `CharsPtr` would point into a temporary `String` that's
freed at the end of the statement.

## JsonStringBuilderMixin

The `JsonStringBuilderMixin` is a mixin that can be used with `StringBuilder` to provide JSON string
formatting capabilities. It automatically escapes special characters in strings when building JSON output.

### Usage

```
import "Srl/StringBuilder";
import "Apm";
Apm.importPackage("Alusus/Json@0.3");
use Srl;

def stringBuilder: StringBuilder[JsonStringBuilderMixin](512, 512);
```

### Format Specifiers

The mixin provides special format specifiers for the `format` method:

- `%js` - Format a `String` value with proper JSON escaping (escapes quotes, backslashes, etc.)
- `%jpc` - Format a `CharsPtr` value with proper JSON escaping
- `%jns` - Format a `Nullable[String]` value, writing `null` if it has no value, otherwise applying the same JSON escaping as `%js`

### Example

```
import "Srl/Console";
import "Srl/StringBuilder";
import "Srl/Nullable";
import "Apm";
Apm.importPackage("Alusus/Json@0.3");
use Srl;

func testJsonStringBuilderMixin {
    def stringBuilder: StringBuilder[JsonStringBuilderMixin](512, 512);
    def stringVal: String("test\"quotes'");
    def charsPtrVal: CharsPtr("test\"quotes'");
    def nullableVal: Nullable[String]("test\"quotes'");
    def nullVal: Nullable[String];
    stringBuilder.format(
        "{ \"name\": %js, \"value\": %jpc, \"nullable\": %jns, \"null\": %jns }",
        stringVal, charsPtrVal, nullableVal, nullVal
    );
    Console.print("%s\n", stringBuilder~cast[String].buf);
}
testJsonStringBuilderMixin();
```

Output:
```
{ "name": "test\"quotes'", "value": "test\"quotes'", "nullable": "test\"quotes'", "null": null }
```

---

## License

This project is licensed under the MIT license. See the `LICENSE` file for details.

