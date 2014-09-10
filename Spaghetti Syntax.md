Spaghetti modules define their interfaces using the Spaghetti Interface Definition Language (IDL). It's a simple language that borrows from C, Java, Haxe and TypeScript alike. An important difference compared to all of these is that Spaghetti IDL does not use semi-colons to separate clauses.

## Language Elements

### Module

Module definitions start with declaring the module name and alias. The module name is a hierarchy of lowercase names separated by periods. The alias is a single title-cased name. If no alias is specified, the default value is calculated by taking the last part of the module name capitalized, and adding a `Module` suffix.

After the module name and alias follow import and extern declarations, and the definition of the module's types and [methods](#methods).

**Syntax:**

```text
module {module_name} [as {module_alias}]

{imports, externs, module types and methods}
```

**Example:**

```text
module com.example.test as TestComponent

import org.spaghetti.Pasta
import org.spaghetti.Sugo
import org.spaghetti.Cheese
import org.spaghetti.Dish

interface Chef {
    Dish cook(Pasta pasta, Sugo sugo, @optional Cheese cheese)
}

Chef createChef()
```

### Import

Similar to languages like Java, `import`s can be used to give a short alias to types declared in other modules. The alias by default is the same as the name of the imported type.

**Syntax:**

```text
import {fully_qualified_name} [as {alias}]
```

**Example:**

```text
import org.spaghetti.Pesto
import org.spaghetti.Anchovies as Fish
```

### Extern Interfaces

Refers to an interface provided by the JavaScript runtime. In some cases extern interfaces can be generic, and thus can receive a comma-separated list of type parameters. Even though the names of the type parameters are never referred to, a name must be specified for them.

**Syntax:**

```text
extern interface {fully_qualified_name}[{type_parameters}]
```

**Example:**

```text
extern interface CanvasRenderingContext2D
```

### Types

Types are named entities. Their fully qualified names are the concatenation of their module's name and their own name.

#### Type parameters

[Interfaces](#interface) and [structs](#struct) can take type parameters. These are similar to generics in Haxe and TypeScript. There is no support for constraints on the values of type parameters (see #107).

#### Interface

Interfaces can contain [methods](#method) only. They can extend other interfaces. It is possible to extend multiple interfaces.

**Syntax:**

```text
interface <name>[<<type_parameters>>] [extends {interface}[<{type_arguments}>] {
    <interface_method>*
}
```

**Example:**

```text
interface Carbonara extends Pasta, Delicious {
    StomachState consume()
}
```

## Formal definition

For more information see the [ANLTR grammar](https://github.com/prezi/spaghetti/blob/master/spaghetti-core/src/main/antlr/Module.g4) of the Spaghetti IDL.