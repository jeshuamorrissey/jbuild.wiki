The WORKSPACE file is a magic file which defines the root of the workspace. It can be named whatever you want (using the `--workspace_filename` flag). It can either be empty, or contain some build configuration information.

# Build Configurations
Build Configurations can be used to control a common set of flags which are passed these flags will be used when building every target. The most common use for these is defining debugging flags (i.e. `-g`) or optimizations (i.e. `-O3`). The WORKSPACE file looks like a BUILD file, but instead of targets you are defining configurations. The special target "all" can be used to apply to all configurations. For example:

```
linux: {
  compile_flags: ["-std=c++11"]

  debug: {
    compile_flags: ["-g"]
  }

  release: {
    compile_flags: ["-O3"]
  }
}
```

You can switch between configurations using the `-c` flag (for example, `jbuild -c debug ...` will use the debug configuration). Any valid option for any target can be placed in the WORKSPACE file (even things like dependencies!). You should probably specify things as absolute paths if you want to do that, though.