<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Classes in HarbourNova 1

*Native class declarations, typed properties, single inheritance, and deterministic object lifetime.*

**Developer overview — updated December 18, 2026**

In HarbourNova 1 (HN1), a class defines the properties and methods of its objects and the members that belong to the class itself. Classes are a native part of the language. The compiler uses the declaration to check member access, argument and result types, inheritance, and implementations supplied in separate source files.

For developers familiar with Harbour, one of the most visible changes is the way HN1 defines a property. **A property has one name and one declaration, whether it stores a value, calculates it, or calls application code to validate an assignment.** A change from direct storage to a getter and setter leaves the caller's syntax unchanged.

HN1 uses `:` for members declared by an application and `:!` for native members supplied by the language. The four declarations below all define application members.

| Declaration | Meaning | Typical use |
| --- | --- | --- |
| `property` | A value associated with one instance | `l_oCustomer:p_cName` |
| `method` | An operation on one instance | `l_oInvoice:CalculateTotal()` |
| `class property` | A value associated with the declaring class | `Configuration:sp_cLanguage` |
| `class method` | An operation that requires no instance | `Currency:FromCode("EUR")` |

Instance members require an object. Class members require the class name, even when called from an instance method of the same class. A class-qualified call requires no object to be constructed first.

## Application and native members

The selector determines where HN looks for a member. Suppose an existing course registration API exposes a Text property named `ClassName`. Keep that name for compatibility. A new application would use `p_cClassName`.

| Expression | Meaning |
| --- | --- |
| `l_oRegistration:ClassName` | The existing API's property, perhaps `"French 101"`. |
| `l_oRegistration:!ClassName` | The runtime class of the registration object. |
| `l_oRegistration:!IsNull` | Whether the reference contains `NULL`. |

HN looks only in the selected namespace. If the application has no `ClassName` property, the first expression fails. It never retrieves the runtime class name as a substitute. An application getter named `IsNull` likewise has no effect on `:!IsNull` or `hn_IsNull()`.

Choose the selector at **each step**. Suppose an invoice has a `Number` property called `p_nBalance`.

```harbour
local l_iScale Integer := l_oInvoice:p_nBalance:!Abs():!Scale
```

HN reads the invoice property, calls the native `Number` method `Abs()` and reads the native `Scale` property of the result. A balance of `-12.50` gives a scale of `2`. Keep the two characters of `:!` together. A property takes no parentheses. A method call requires them, even when it takes no arguments.

## One declaration per class

A `class` … `endclass` declaration defines the base class, visibility sections, properties, method signatures, and any constructor or destructor. Each class has one such declaration. Method and accessor bodies can appear in the declaration or in other `.hnp` files.

This gives the compiler, build tools, and editor a common description of the class. For example, the editor can identify a member as a property and locate its getter and setter even when the declaration and the two bodies occupy three different files.

In Harbour, developers may have used `DATA` or `VAR` for instance data and `ACCESS` and `ASSIGN` for custom behavior. HN1 brings these forms together under `property`. For members owned by the class, HN1 uses `class property` and `class method`. The keyword `static` retains its meaning for variables.

## Stored and calculated properties

A stored property needs only a name. Its declaration can also specify a datatype, a restriction on writing, and an initial value. The following examples show separate excerpts from a class declaration.

```harbour
    public
        property p_cDescription Text
        property p_nUnitPrice   Number  := 0
        property p_iQuantity    Integer := 1
```

An explicit datatype applies to subsequent assignments. Without one, the initial value does not permanently determine the property's type. A property without an initializer follows the ordinary initialization rules for its datatype. A declaration of `Integer` alone does not imply an initial value of zero.

A calculated property uses the same declaration followed by a getter. For example, a line amount can be derived from two stored values.

```harbour
    public
        property p_nAmount Number
            get
            return ::p_nUnitPrice*::p_iQuantity
            endget
        endproperty
```

Inside an instance method or accessor, `::` selects an application member of the current object. A caller reads `l_oLine:p_nAmount` just as it reads `l_oLine:p_nUnitPrice`. The getter runs on each read. There is no additional amount to store or keep synchronized with the quantity and price.

### Getters and setters

A custom property has a `get` block and an optional `set` block. The getter takes no arguments and returns a value that satisfies the property's type declaration. The setter receives one argument of that same type.

When the property needs storage, the class declares it explicitly. The following class fragment uses a private property to hold the value between calls.

```harbour
    private
        property p_iStoredLimit Integer := 0

    public
        property p_iLimit Integer
            get
            return ::p_iStoredLimit
            endget

            set(par_iValue)
            if par_iValue:!IsNull
                par_iValue := 0
            endif
            ::p_iStoredLimit := par_iValue
            endset
        endproperty
```

Assigning to `::p_iLimit` inside its own setter would call that setter again. Assigning to `::p_iStoredLimit` writes directly to the private storage.

A successful assignment expression yields the incoming value after type checking and conversion. In this example, `(l_oOptions:p_iLimit := NULL)` yields `NULL`, while a subsequent read returns `0`. HN does not call the getter to obtain the result of the assignment.

A compound assignment such as `l_oOptions:p_iLimit += 1` evaluates the object expression once, reads the property once, calculates the new value, and writes once. This evaluation order applies to stored and custom properties. The operation is not automatically atomic.

## Visibility and write access

The visibility section controls access to a method and determines who can read a property.

| Section | Access |
| --- | --- |
| `public` | Any caller. This is the default. |
| `protected` | The declaring class and its descendants. |
| `private` | The declaring class alone. |

A class can give callers permission to read a property and reserve the right to change it.

```harbour
    public
        property p_iOrderId Integer write init
        property p_cStatus  Text    write protected := "Draft"
        property p_lPosted  Boolean write private   := false
```

All three values are publicly readable. Their write permissions differ.

- `write init` applies only to stored instance properties. The initializer and the declaring class's constructor can assign the value during that class's construction stage. This permission excludes helper methods and descendant constructors.
- `write protected` allows the declaring class and its descendants to change the value.
- `write private` allows the declaring class to change the value throughout the object's lifetime.

A `write protected` or `write private` clause must narrow the read visibility. It applies to an ordinary stored property or to a custom setter. A property with only a getter cannot be assigned through that property at all.

**Write access, mutability, and inheritance are separate decisions.** A getter can return a mutable Array. Preventing replacement of the property does not freeze the Array's elements. Likewise, declaring a property `final` prevents an override and leaves its write permissions unchanged.

## Method signatures and class types

Methods share HN's function rules for positional and named arguments, default values, required parameters, explicit reference parameters, and return values. A method can declare multiple results, with the same receiving rules as a function.

```harbour
    public
        method GetPosition() returns (Integer,Integer)
```

The caller can receive both values with `l_iRow,l_iColumn := l_oGrid:GetPosition()`. The number, order, and types of the results form part of the method's signature.

A class name can appear as a type in a variable, property, parameter, or result declaration.

```harbour
    public
        method Save(par_oDocument Document Required) returns Boolean
```

`Document` admits an instance of that class or one of its descendants. An unrelated class with the same member names does not satisfy the declaration. Passing a descendant through a base-class parameter preserves the complete object, its identity, and its overridden behavior. The general `Object` type is available when no particular class is required.

As with functions, `Required` enforces the presence of an argument. An explicit `NULL` satisfies the presence requirement. An operation that needs a non-NULL object must also check that condition.

## Inheritance and overriding

HN1 supports single inheritance. A class can stand on its own or name one immediate base with `inherits`. There is no implicit universal base class.

An inherited application method or property can be replaced only by an explicit, compatible `override`. The base class must supply an eligible application member. A native member with the same name gives the descendant no override rights.

When migrating an earlier presence override, decide what the caller needs. Test for a missing invoice with `l_oInvoice:!IsNull`. On a present invoice, a getter such as `l_oInvoice:p_lHasNoLines` can check whether the invoice has any lines. If an existing API requires the name `IsNull`, keep the spelling `l_oInvoice:IsNull`. Declare the getter with `override` only when it replaces an eligible application property inherited from the base class.

| Rule | Method override | Property override |
| --- | --- | --- |
| Type contract | Preserve parameters, caller-visible names, passing modes, defaults, required arguments, and results. | Preserve the complete property type, including any constraints. |
| Visibility | May stay the same or become wider. | Read visibility and write permissions must match exactly. |
| Implementation | Supply the replacement method, optionally calling `super:`. | Supply each required accessor or explicitly reuse an inherited accessor. |

A descendant can retain the base getter and add validation to the setter. Here the base class declares `p_cCode` as a publicly readable and writable Text property. The application supplies `ValidateCode()`.

```harbour
    public
        override property p_cCode Text
            get inherited
            set(par_cValue)
            ValidateCode(par_cValue)
            super:p_cCode := par_cValue
            endset
        endproperty
```

`super:` starts the search at the immediate base of the class containing the implementation. The operation still acts on the same object and respects the base member's access rules. The complementary form, `set inherited`, retains the base setter when the descendant provides its own getter.

If the inherited property has storage, that storage and its initializer remain with the original declaration. An override creates no duplicate field. A `write init` property must retain its stored form.

### Abstract and final members

An abstract class can provide common behavior while leaving specific operations to descendants. HN1 supports abstract instance properties as well as abstract methods.

```harbour
class Shape abstract
    public
        abstract property p_nArea Number
            get
        endproperty

        abstract method Draw()
endclass
```

The declaration requires a readable area and a drawing operation. It allocates no storage for the area. A concrete descendant must implement the getter and the method before it can be instantiated. An abstract property requiring both a getter and a setter can also receive its first implementation as a stored `override property`.

A `final` class cannot be extended. A `final method` or `final property` closes just that member to further overriding. A class can therefore fix one part of its behavior and allow specialization elsewhere.

## Construction and initialization order

The expression `ClassName(arguments)` constructs an object. A class can declare at most one constructor using `constructor New(...)`. HN invokes it automatically. There is no separate `:New()` call.

A derived class can specify the arguments to pass to its base constructor. This excerpt assumes the derived class has a stored Text property named `p_cName`.

```harbour
    public
        constructor New(par_iId Integer Required,par_cName Text Required) super(par_iId)
        ::p_cName := par_cName

        return
        endconstructor
```

`super(par_iId)` passes the identifier to the base constructor. The derived constructor assigns the name. The base call belongs in the declaration, so its arguments are known before either constructor body runs.

Construction proceeds from the base class to the most derived class on a single object. At each level HN evaluates the stored instance initializers in declaration order and then executes that class's constructor body. Initializers run separately for every instance. An Array literal therefore supplies a fresh Array each time.

Omitting `super(...)` requests a base constructor call with no supplied arguments. If the class declares no constructor of its own, an implicit no-argument constructor is available when the required base construction permits it.

During construction, calls on the unfinished instance can reach only the active class and its ancestors. This prevents an override from using descendant properties before they have been initialized. The constructor cannot publish the unfinished object in a collection, global variable, or retained callback.

The caller receives the object only after all stages succeed. The application coding standard calls for an explicit bare `return` at the end of a constructor. Returning `self`, `NULL`, or another expression is invalid. If construction fails, an assignment to an existing variable leaves its previous value in place.

## Class properties, class methods, and synchronization

Class properties and class methods belong to their declaring class. A class method has no instance receiver. It uses the class name to access class properties, even within its own implementation.

```harbour
class NumberSeries
    private
        class property sp_iLast Integer := 0

    public
        class sync method NextValue() returns Integer
        NumberSeries:sp_iLast += 1

        return NumberSeries:sp_iLast
        endmethod
endclass
```

All calls to `NumberSeries:NextValue()` share one counter for that generation of the class in the application runtime. Inheritance, another library alias, or another thread does not create a second counter. Separate processes have separate state.

Class initialization takes place on first active use. Constructing an instance, calling a class method, or accessing a class property requires the class to be ready. HN prepares the base class first, evaluates the class property initializers in declaration order, and makes the completed state available to other callers. An initialization failure is retained for that generation. A later call does not silently repeat the initialization.

**Initialization and subsequent updates are distinct concurrency concerns.** In `NextValue()`, the `sync` modifier protects the increment and the return of its result as one operation.

| Declaration | Scope of synchronization |
| --- | --- |
| `sync method` | The particular object receiving the call. |
| `class sync method` | The class that declares the method. |

Synchronized methods on the same owner share its protection. An override must preserve the synchronization requirement. Argument evaluation occurs before entry into the protected body.

HN1 reserves synchronized methods for short operations. Blocking I/O, Task or Queue waits, and suspension are excluded. Synchronization by itself grants no permission to pass an object or an external resource to another Task.

## Method references and the Callable datatype

A method can be invoked immediately or saved for later execution. HN1 uses `@` and empty parentheses to obtain a `Callable` for a named function, an instance method, or a class method.

| Expression | Effect |
| --- | --- |
| `l_oReport:Render("PDF")` | Executes the method immediately with one argument. |
| `@l_oReport:Render()` | Saves the method bound to this particular report object. |
| `@Report:Create()` | Saves a class method declared by `Report`. |
| `@FormatAmount()` | Saves a named function. |

The empty parentheses are part of the reference syntax even when the method takes arguments. Supply the arguments when invoking the saved Callable with `:Exec(...)`.

```harbour
local l_fnRender Callable := @l_oReport:Render()
local l_cOutput  Text     := l_fnRender:Exec("PDF")
```

The instance expression is evaluated once when the reference is acquired. Reassigning or releasing `l_oReport` later leaves the Callable bound to the original object. A class method reference requires no instance. Acquiring it alone does not trigger class initialization.

**HN1 does not allow a direct reference to a property.** A program can read `l_oReport:p_cTitle` or assign to it when permitted. It cannot use `@l_oReport:p_cTitle` to pass the property by reference. This rule also applies to stored properties. HN1 also excludes `@super:Method()`.

A Callable and a CodeBlock are distinct datatypes. Both use the special invocation form `:Exec(...)` and run synchronously. For example, the body of a saved calculation can call `:!Round(2)` on a Number. The caller still invokes the calculation through `:Exec(...)`.

## Object identity and lifetime

Assigning an object to another variable copies the reference. Both variables identify the same instance, and changes through one reference are visible through the other. HN allows shared references and rejects assignments that would introduce direct or indirect reference cycles, including cycles through collections.

Two native, read-only properties identify the class and its origin.

| Property | Value |
| --- | --- |
| `:!ClassName` | The canonical, unqualified name of the actual class, even through a base-class reference. |
| `:!LibraryAlias` | The library alias used when the object was created, or `NULL` if it was created without one. |

Passing an object through another library leaves its original alias unchanged. An application can declare `ClassName` or `LibraryAlias` independently. Neither declaration changes the corresponding native property. Both native properties yield `NULL` for a `NULL` reference of an applicable object type.

### Automatic destruction and explicit release

Ordinarily, HN destroys an object as soon as its last retained reference and active use have ended. A variable, collection, property, or bound method can keep an object alive. A routine returning an object transfers the reference to its caller before giving up its own.

```harbour
local l_oFirst  Document := Document()
local l_oSecond Document := l_oFirst

release l_oFirst
```

`release` assigns `NULL` to the variable and releases its previous reference. The variable remains declared and reusable. Here the object remains available through `l_oSecond`.

A class can define an optional, unnamed `destructor` with no parameters or return value. For a fully constructed object, HN starts with the most derived class, runs its destructor, releases its stored instance properties in reverse declaration order, and continues with the base class. The runtime handles each level automatically.

If construction fails, HN releases the resources acquired in the failing stage and runs destructors only for stages that completed successfully. The original construction error remains primary if cleanup also fails.

### Receiver selection and scope-based cleanup

Both `with` and `using` establish a receiver for leading-colon member access. The word `this` refers to the innermost selected object. Within an instance method, `self` and `::` continue to refer to the method's own receiver.

| Construct | What it selects | What happens on exit |
| --- | --- | --- |
| `with expression` … `endwith` | The result of evaluating the expression once. | The block releases its reference. Ordinary lifetime rules apply. |
| `using ClassName(...)` … `endusing` | An object constructed directly for the block. | The block closes the object, even if another reference remains. |

```harbour
with l_oWindow
    :p_cTitle := "Summary"
endwith
```

```harbour
using ExportSession()
    WriteResults(this)
endusing
```

The `with` block selects an existing window. The `using` block constructs an instance of the application's `ExportSession` class and passes it to `WriteResults()`. Cleanup runs on normal completion, early return, or exception. HN1 requires direct construction in the `using` header.

After closure, remaining references and saved methods can no longer access the object's ordinary members. The native `:!ClassName` and `:!LibraryAlias` observations remain available. Releasing the last closed reference does not run the destructor again.

## Separate compilation of class members

A class can occupy one file or group its implementations by responsibility across multiple files. Each separate implementation identifies the class to which it belongs.

For example, a class named `Rectangle` can declare `method Area() returns Number` and place the body in a separate file.

```harbour
method Rectangle:Area() returns Number
return ::p_nWidth*::p_nHeight
endmethod
```

An ordinary method implementation qualifies the method name with its owner. A separately implemented accessor, constructor, or destructor places the owner after its header.

| Separate implementation | Header |
| --- | --- |
| Instance method | `method Rectangle:Area() returns Number` |
| Class method | `class method Currency:FromCode(par_cCode Text Required) returns Currency` |
| Getter | `get p_cName class Customer` |
| Setter | `set p_cName(par_cValue) class Customer` |
| Constructor | `constructor New(par_iId Integer Required) class Customer` |
| Destructor | `destructor class ExportSession` |

A concrete property with a bare `get` or `set` in its declaration requires the corresponding body elsewhere. A separate constructor body leaves the `super(...)` clause on the original declaration. No `external` keyword or second class declaration is needed.

The compiler and build tools detect missing, duplicate, and mismatched implementations. Private and protected access follows class membership, regardless of source file location.

These rules allow the public declaration to remain stable as the implementation evolves. Moving a method to another file, adding validation to a setter, or supplying a specialized implementation in a descendant can all preserve the source code that uses the class.

## Related reading

- [Multiple return values in HarbourNova](HarbourNova_Multiple_Returns_Developer_Overview.md)
- [Local SQL and row objects](HarbourNova_Local_SQL_Developer_Overview.md#results-remain-useful-to-ordinary-hn-code)
- [The HN1 Number datatype](HarbourNova_HN1_Number_Data_Type.md)
- [Building HarbourNova applications](HarbourNova_Build_Toolset_Developer_Overview.md)
- [Browse the public HarbourNova design articles](.)
- [HarbourNova users community](https://groups.google.com/g/harbournova-users)
