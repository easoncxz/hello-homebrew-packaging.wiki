I'm using the C programming language as an example for all compiled languages. I'm using the GNU gcc compiler available to me via Homebrew as `gcc@9`, but since the program is so trivial and uses close to no code, any GCC should do. Here's the first commit that defines the app and sets up a build system that couldn't be simpler: <https://github.com/easoncxz/hello-homebrew-packaging/commit/66aae0a1a671d5f4af5f41435146b9dee55648dd>

Our program looks like this:

`src/hello-homebrew-packaging.c`:

```c
#include <stdio.h>

static const char * const VERSION = "0.0.1";

int main() {
    printf("Hello Homebrew packaging! (version: %s)\n", VERSION);
    return 0;
}
```

On my local dev machine, I can run: (`$` is the shell prompt; the lines starting with `+` are part of the output. This is how Bash displays the commands it runs when I call `set -x`.)

```
$ ./build.sh
+ '[' '!' -d bin/ ']'
+ mkdir bin/
+ gcc-9 -o bin/hello-homebrew-packaging src/hello-homebrew-packaging.c
```

and I'll have my program ready to run:

```
$ ./bin/hello-homebrew-packaging
Hello Homebrew packaging! (version: 0.0.1)
```

At this point our directory tree looks like this:

```
$ tree
.
├── bin
│   └── hello-homebrew-packaging
├── build.sh
└── src
    └── hello-homebrew-packaging.c

2 directories, 3 files
```

Now we're ready to package this app up somehow, to make it conveniently available to other people in the world.

> Continue reading: [Step 2: Publishing as a source-only package][step-2]

[step-2]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package
