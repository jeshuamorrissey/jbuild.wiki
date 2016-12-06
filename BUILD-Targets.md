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

Full example:

```
main: {
  type: c++/binary
  srcs: ["main.cc", "util.cc"]
  hdrs: ["include/util.h"]
  deps: ["//third_party/gflags"]
  data: ["data.in"]
  includes: ["include"]
  
  linux: {
    compile_flags: ["-std=c++11"]
    link_flags: ["-lpthread"]
  }

  windows: {
    libs: ["pthread.lib"]
  }
}
```

# Filegroups
Filegroup targets are used to refer to a common grouping of files (they could be source files, header files, data files, whatever). The following options are available:

- `type`: must be `filegroup`
- `files`: A list if files or other filegroups. These files make up this filegroup.

A full example:

```
files: {
  type: filegroup
  files: ["a.in", "b.in"]
}
```

# Genrules
Genrule targets are used to generate input files (e.g. source files, header files) based on some input templates. This may be useful for porting legacy code to `jbuild`, or perhaps generating large swaths of code. The following options are available:

- `type`: must be `genrule`
- `in`: A list of files or filegroups. These files are the "input" files to the genrule. These files will be copied to a temporary directory in which the command will be run. This directory will have **the same structure as the workspace**.
- `out`: A list of output filenames to be generated. These files will be placed in `bin/gen/...` in the same package as the genrule. So a genrule `//a/b/c_gen` with output `a.cc` will output to `bin/gen/a/b/a.cc`.
- `deps`: A list of C++ binary targets. These binaries will be built and will be available during execution of the genrule.
- `cmds`: A list of shell commands to run. All commands must be absolute or the programs must be on the path. To run a command and output to a file, us the redirection syntax (e.g. `echo abc > out.data > out2.data` will output `abc` to both `out.data` and `out2.data`. This is **not** as powerful as normal redirection. You cannot do input redirection. Your command cannot contain the `>` character.

A full example:

```
gen_pass: {
  type: genrule
  in: ["printer.cc.in"]
  out: ["pa.cc", "ss.cc"]
  cmds: [
    "sed 's/@WORD@/PA/' printer.cc.in > pa.cc",
    "sed 's/@WORD@/SS/' printer.cc.in > ss.cc",
  ]
}
```