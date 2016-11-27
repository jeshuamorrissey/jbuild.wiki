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

# External Repos
In the WORKSPACE file, you can specify any number of external repositories to draw from. Currently only git-based repositories are supported. They should have the following format:

```
external: {
  googletest: {
    type: git
    url: "https://github.com/google/googletest"
    branch: "release-1.8.0"
    build: "build_files/BUILD.googletest"
    dir: "//third_party/googletest"
  }
}
```

This will create a new target `//third_party/googletest` which is a checkout of the git repository at `https://github.com/google/googletest` with branch `release-1.8.0`. The BUILD file used for this dependency is located at `build_files/BUILD.googletest` (relative to workspace root). Currently all options must be set.

This dependency can be used like any other. Let's say `BUILD.googletest` looked like this:

```
googletest: {
  type: c++/library
  ...
}

main: {
  type: c++/library
  srcs: ["googletest/src/gtest_main.cc"]
  deps: [
    ":googletest"
  ]
}
```

...  you could reference it from another BUILD file like so:

```
main: {
	type: c++/test
	srcs: ["main.cc"]
	deps: ["//third_party/googletest:main"]
}
```

Before building, jbuild will clone the repository to your home directory and all files will be built from that. Note that all build files will still be placed in the bin directory used by your files. Flags for controlling these changes:

```
-clean_external_repos
	If set to true, remove external repos when cleaning.
-external_repo_dir string
    	The absolute path to the location to store external repos. If blank, defaults to a location within the user's home directory.
-external_repo_key string
    	The key in the WORKSPACE file that will be loaded as an external repo list. (default "external")
-update_externals
    	If set to true, external repositories will be updated.
```