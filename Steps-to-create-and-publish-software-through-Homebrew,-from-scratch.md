This repository is an example of creating a piece of software and publishing it to the world using Mac Homebrew.

We start from a blank Git repo with no software or configuration whatsoever. By using Mac Homebrew, Travis CI, Github Actions, Bintray, and the [homebrew_automation][auto] Gem which I authored, we aim for a situation where our users are able to use `brew install easoncxz/tap/hello-homebrew-packaging` to install this app, where a pre-built binary of each version of this app will automatically be built and published upon creation of every new Git tag pushed to this Github repo. The idea is that once I set this deployment pipeline up,

- I can focus on writing my software, and not need to worry about packaging or how to release new versions of it again, and
- My users will be able to upgrade to newer versions of my app by using the usual Homebrew commands they already know, and also not need to compile my app on their machine, since my app could potentially require lots of compilers and build tools to run and take a lot of time, internet download traffic, and disk space.

Let's begin!

# Creating the app

I'm using the C language as an example for all compiled languages. I'm using the GNU gcc compiler available to me via Homebrew as `gcc@9`, but since the program is so trivial and uses close to no code, any GCC should do. Here's the first commit that defines the app and sets up a build system that couldn't be simpler:

<https://github.com/easoncxz/hello-homebrew-packaging/commit/66aae0a1a671d5f4af5f41435146b9dee55648dd>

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

[auto]: https://github.com/easoncxz/homebrew-automation