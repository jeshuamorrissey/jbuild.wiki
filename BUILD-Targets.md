# Common Mechanisms
In any configuration file, you can specify platform dependent properties by specifying an object with a particular name. For example, if you had a filegroup which had different files on Windows/Linux, you might do something like this:

```
fg: {
  type: filegroup
  files: ["common.file"]
  
  linux: {
    files: ["linux/specific.file"]
  }

  windows: {
    files: ["windows/specific.file"]
  }
}
```

This means that on Linux, the filegroup will contain `["common.file", "linux/specific.file"]`, but on Windows it will contain `["common.file", "windows/specific.file"]`.

# C++ BUILD Targets
The following attributes are available when defining a C++ target.
- `type` (req): Either `c++/binary`, `c++/library` or `c++/test`.
  - `c++/binary` is an executable binary. It should (somewhere) contain a `main()` function (or equivalent). The output of a target called `main` will be `main` (Linux) or `main.exe` (Windows).
  - `c++/library` is a library of object files. Only static linking is currently supported (so no `.dll` or `.so` files). The output of a target called `main` will be `main.a` (Linux) or `main.lib` (Windows).
  - `c++/test` is a special case of `c++/binary`. It should also produce an executable binary, but this binary is expected to contain test code. When executed, a return value of 0 can be used to indicate success, while anything else is an error.
- `srcs`: Either a list of files, globs, references to `filegroup` targets or `genrule` targets. Globs must be prefixed with `glob:`. C++ source files (based on extension) within the output of the `genrule` targets will be compiled as source files. Will define which source files are to be build for the given target. 
- `hdrs`: Either a list of files, globs, references to `filegroup` targets or `genrule` targets. Globs must be prefixed with `glob:`. C++ header files (based on extension) within the output of the `genrule` targets will be added as headers. Will define which header files are included with the target. Although not built, this will be used to determine whether the target must be rebuilt.
- `data`: Either a list of files, globs or references to `filegroup` targets. Globs must be prefixed with `glob:`. Will define a set of files which will be copied to the target's output directory upon completion.
- `deps`: A list of `c++/library` or `genrule` targets. If this target is an executable target, these libraries will be directly linked in. Otherwise, these dependencies will be bundled within this output file. If the target is a genrule, the requested files will be generated first.
- `compile_flags`: A list of strings. These compile flags will be passed to the compiler when building this target and all targets that depend on this.
- `link_flags`: A list of strings. These link flags will be passed to the linked when building this target and all targets which depend on this.
- `includes`: A list of directories. These directories will be added to the include path for this target and all targets which depend on this. This is useful for external libraries which enforce a specific include-path convention.
- `libs`: A list of files, globs or `filegroup` targets. Globs must be prefixed with `glob:`. A list of pre-built static libraries which will be included when linking.