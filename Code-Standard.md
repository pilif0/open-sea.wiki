## Names

### Identifiers
- Class and structure names: `PascalCase`
- Variables and functions: `snake_case`
- Namespaces: `snake_case`
- Enumerations: `snake_case`

### File Extensions
- C++ source files: `.cpp`
- C++ header files: `.h`

## Layout
Use 4 spaces as indentation.
A general example of code layout:

```
struct Cable {
    int x;
    // ...
};

class Dog : Animal {
    public:
        int boo;
        // ...
    protected:
        // ...
    private:
        // ...
};

double foo(int x) {
    if (x > 0) {
        // ...
    }

    switch (x) {
        case 0:
            // ...
            break;
        case amazing:
            // ...
            break;
        default:
            // ...
            break;
    }

    if (x > 0) {
        x++;
    }

    if (x < 0) {
        something();
    } else {
        something_else();
    }

    return some_value;
}
```

### Comments
Comment blocks should use `// `, not `/* */`.
Each independent comment should start with a space and a capitalised word.
When one comment requires more than one line, indent the next line one extra level while keeping the `//` at the same level:

```
// This is a multiline comment with the
//  second line properly indented.
```

### Documentation
Anything that is not entirely trivial must include documentation.
This includes:

- files (all header and source files containing any documentation),
- namespaces,
- groups (modules),
- classes and structures including their members,
- global variables and functions.

### Line Length
Lines should be kept within 120 characters, including comments.

## Other Standards

### Use `nullptr`
Use the C++11 special type `nullptr` instead of `0` or `NULL` when indicating a null pointer.

### Never Use `using` in a Header File
This causes the namespace you are `using` to be pulled into the namespace of the header file.

### Include Guards
Every header file must contain a distinctly named guard to prevent including the same header multiple times.

### Member Variable Initialisation
Member variables should be initialised using the constructor's _member initializer list_, as opposed to the constructor body.
If the value is constant and not dependent on a constructor argument, the _default member initializer_ should be used (i.e. initialisation in the class body).

### Forward Declaration
Forward declaration should be used when possible to simplify build.

### Namespaces
All identifiers must be declared in appropriately named namespaces.
This makes sure there are no conflicts with other libraries.

### Preprocessor Macros
Avoid preprocessor macros if at all possible, using instead appropriate constant expressions.

### Local Variable Scope
Local variables should be declared as close to their first use as possible and in as deep a scope as possible.
This helps decrease the memory used and helps compiler optimisation.

### Exceptions
Exceptions should be used to indicate errors, not return values.

### Minimise Raw Memory Access
Raw memory access, allocation and deallocation is prone to errors and often results in errors and leaks.
C++11 has tools to avoid this, and they should be used whenever possible.

### Minimise Global Data
Global data can lead to unintended side-effects, so avoid it unless there is a particular reason to use it.

### Use `const` Where Possible
The `const` keyword lets the compiler optimise better and prevents it from unnecessarily copying data.

### Prefer Stack to Heap
Keeping data on the stack makes memory management much easier.
Heap should be used only when there is a concrete reason for it (for example when the data will be needed outside of the function).

### Non-Inline Object or Function Definitions in Header Files
These are not allowed, as they could lead to linkage errors (one-definition rule) when including the header file into multiple files.

```
// Wrong
namespace Foo {
    int x = 7;
    int xx() { return x+x; }
}

// Correct
namespace Foo {
    inline int x = 7;
    inline int xx() { return x+x; }
}
```

### Include Header Files Before Any Other Code
Header files should be included before any other code to improve readability.
This also minimizes the effect of context on the code.

### Smart Pointer Creation
Smart pointers (`shared_ptr`, `unique_ptr`) should be created with the corresponding `make_***` function, not the constructor with `new`.
Same for `reset`  calls with `new`.

```
// Wrong
auto my_ptr = std::shared_ptr<MyPair>(new MyPair(1, 2));

// Correct
auto my_ptr = std::make_shared<MyPair>(1, 2);
```

## Single-argument Constructors
Constructors callable with a single argument should be marked explicit, to prevent unintentional implicit conversions.

## Unused and Unnamed Parameters
Any unused parameters should have their name commented out.
Do not remove the name fully, as this would make it less clear what the parameter is and make potential later usage harder and less consistent.

## Anything Else
For anything not stated above, the inclination is to go with precedent in the project or the [CppCoreGuidelines][1].

## Sources
- [lefticus' C++ Coding Standards](https://gist.github.com/lefticus/10191322)
- [CppCoreGuidelines][1]

[1]:https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md
