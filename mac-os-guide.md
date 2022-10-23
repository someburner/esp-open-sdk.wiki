# Mac OS

TODO.

## Refs
[gcc patch?
](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=92061#c5)

https://github.com/jcmvbkbc/crosstool-NG/commit/f7b1ece00f2488530140923c7529ee7399b46573

monterey: https://github.com/matthewmascord/esp-open-sdk/commit/a621afdc16ceace08a5220486cf22b4101630d93
https://github.com/matthewmascord/esp-open-sdk/blob/a621afdc16ceace08a5220486cf22b4101630d93/README.md

Catalina: https://github.com/matthewmascord/esp-open-sdk/commit/feb71c170025f71173d71dcbb46b629b593d2ef4

```
[ALL  ]    22 warnings generated.
[ALL  ]    aarch64-build_apple-darwin21.6.0-g++   -g -I/Volumes/build/sdks/sdk2-lwip213-test/crosstool-ng/.build/xtensa-lx106-elf/buildtools/include   -Qunused-arguments -fno-common -fbracket-depth=512   -DIN_GCC  -DCROSS_DIRECTORY_STRUCTURE  -fno-strict-aliasing -fno-exceptions -fno-rtti -fasynchronous-unwind-tables -W -Wall -Wno-narrowing -Wwrite-strings -Wcast-qual -Wmissing-format-attribute -Woverloaded-virtual -pedantic -Wno-long-long -Wno-variadic-macros -Wno-overlength-strings   -DHAVE_CONFIG_H -DGENERATOR_FILE -fno-PIE -L/Volumes/build/sdks/sdk2-lwip213-test/crosstool-ng/.build/xtensa-lx106-elf/buildtools/lib   -framework CoreFoundation -no-pie -o build/gencondmd 	    build/gencondmd.o ../build-aarch64-build_apple-darwin21.6.0/libiberty/libiberty.a
[ALL  ]    ld: warning: -no_pie is deprecated when targeting new OS versions
[ALL  ]    ld: warning: -no_pie ignored for arm64
[ALL  ]    Undefined symbols for architecture arm64:
[ALL  ]      "_reload_completed", referenced from:
[ALL  ]          ___cxx_global_var_init in gencondmd.o
[ALL  ]    ld: symbol(s) not found for architecture arm64
[ERROR]    clang: error: linker command failed with exit code 1 (use -v to see invocation)
[ERROR]    make[1]: *** [build/gencondmd] Error 1
[ERROR]  
```


host hooks

https://github.com/riscv-collab/riscv-gnu-toolchain/issues/800

https://github.com/haiku/buildtools/commit/9c6e71079b46ad5433165feaa2001450f2017b56

```
XTRA]    Building final gcc compiler
[ERROR]    clang: error: unsupported option '-print-multi-os-directory'
[ERROR]    clang: error: no input files
[ERROR]    clang: error: linker command failed with exit code 1 (use -v to see invocation)
[ERROR]    make[4]: *** [libcc1plugin.la] Error 1
[ERROR]    make[4]: *** Waiting for unfinished jobs....
[ERROR]    make[3]: *** [all] Error 2
[ERROR]    make[2]: *** [all-libcc1] Error 2
[ERROR]    make[2]: *** Waiting for unfinished jobs....
[ERROR]    make[1]: *** [all] Error 2

```