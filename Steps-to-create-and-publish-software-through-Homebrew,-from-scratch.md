This repository is an example of creating a piece of software and publishing it to the world using Mac Homebrew.

We start from a blank Git repo with no software or configuration whatsoever. By using Mac Homebrew, Travis CI, Github Actions, Bintray, and the [homebrew_automation](https://github.com/easoncxz/homebrew-automation) Gem which I authored, we aim for a situation where our users are able to use `brew install easoncxz/tap/hello-homebrew-packaging` to install this app, where a pre-built binary of each version of this app will automatically be built and published upon creation of every new Git tag pushed to this Github repo. The idea is that once I set this deployment pipeline up,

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

# Publishing as a source-only package

In Homebrew's beer-themed terminology, a collection of software packages from which you can install something is called a _Tap_. Each package is called a _Formula_. The default and most common situation (and indeed the only setup I've tried out) is that a Tap is implemented as a Github repository, and each Formula is defined by a `.rb` file in a directory named `Formula` by convention. The official Homebrew documentation about this can be found in the [Taps (Third-Party Repositories)](https://docs.brew.sh/Taps) page.

- Create a new Github repository to be used as your Homebrew tap.

The repository name should start with `homebrew-`, e.g. `homebrew-tap239`; Homebrew will then refer to this tap as `yourgithubname/tap239` in `brew` commands, such as `brew tap yourgithubname/tap239`.

Earlier, I've already created a Github repository for use as my own Homebrew Tap: [easoncxz/homebrew-tap](https://github.com/easoncxz/homebrew-tap), so instead of creating another Tap repo for this demonstration, I'll just use my existing one. My [initial commit](https://github.com/easoncxz/homebrew-tap/commit/147dac1d2104ce0dfe50592344e07895cb379d82) in that Tap repo only adds a README and a LICENSE; even an empty repo and no files at all would do.

Now let's create a `.rb` Formula file!

- Create a `Formula` directory.
- Create a file named `hello-homebrew-packaging.rb` inside the `Formula` directory.

What should we write? What is the syntax for a Formula file? Well, we can find out by:

- Reading the official Homebrew docs: [Formula Cookbook](https://docs.brew.sh/Formula-Cookbook), and
- Looking at examples of official packages in Homebrew's default tap: [homebrew/core](https://github.com/Homebrew/homebrew-core). For example [`Formula/hello.rb`](https://github.com/Homebrew/homebrew-core/blob/master/Formula/hello.rb), as the Formula file for the [GNU Hello](https://www.gnu.org/software/hello/) app.

After some reading, it appears the simplest Formula file we can create probably looks like this:

```ruby
class HelloHomebrewPackaging < Formula
  desc("A program to demonstrate Homebrew packaging")
  homepage("https://github.com/easoncxz/hello-homebrew-packaging")
  url("https://github.com/easoncxz/hello-homebrew-packaging/archive/v0.0.1.tar.gz")
  sha256("520c20c76b3530a3cc01c565c28d70bb54ab45cb472b5e8a1ad88d6d6e83f1c0")
  depends_on("gcc@9" => :build)
  def install
    system("./build.sh")
    bin.install("bin/hello-homebrew-packaging")
  end
  test do
    system("hello-homebrew-packaging")
  end
end
```

Let me explain how I obtained the specific details I wrote in the file above.

- I made up a name `HelloHomebrewPackaging`, since they seem to use UpperPascalCase names for Ruby classes.
- I straight-up blindly copied the `< Formula` class-inheritance clause, and the `desc` and `homepage` fields.
- I similarly just guessed the `def install`, the `bin.install`, and the `test do`, based on examples I found from the `homebrew/core` Tap. I know `system` is how you run a shell command from Ruby source code.
- I carefully included the `depends_on` clause, imitating the syntax I saw from examples. I think this is important, because I'm using GNU gcc 9 via the `gcc-9` command in my `build.sh`, and of course my users may not have gcc-9 installed at all. I believe Homebrew will do the equivalent of `brew install gcc@9` on my user's system before my app gets built (on my user's system).

The bits specific to this app:

- `https://github.com/easoncxz/hello-homebrew-packaging/archive/v0.0.1.tar.gz` comes from Github. When I manually ran `git tag v0.0.1` and then `git push --tags` locally, upon receiving the new tag, Github automatically bundles up my code and makes it available as a `.tar.gz` file. This file is the source distribution tarball, sometimes referred to as an "sdist" ("s" for "source").
- `520c20c76b3530a3cc01c565c28d70bb54ab45cb472b5e8a1ad88d6d6e83f1c0` is the SHA256 checksum of the source tarball. Since it is Github who has created this file, I don't actually know what the checksum is. Maybe Github has an API somewhere for us to ask what the checksum is, but I just did the simple and obvious thing: I downloaded this file and calculated its checksum. On macOS:

```
$ curl -OL https://github.com/easoncxz/hello-homebrew-packaging/archive/v0.0.1.tar.gz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   141  100   141    0     0    242      0 --:--:-- --:--:-- --:--:--   241
100   595  100   595    0     0    597      0 --:--:-- --:--:-- --:--:--   597

$ % tar -tf v0.0.1.tar.gz
hello-homebrew-packaging-0.0.1/
hello-homebrew-packaging-0.0.1/.gitignore
hello-homebrew-packaging-0.0.1/build.sh
hello-homebrew-packaging-0.0.1/src/
hello-homebrew-packaging-0.0.1/src/hello-homebrew-packaging.c

$ shasum -a 256 v0.0.1.tar.gz
520c20c76b3530a3cc01c565c28d70bb54ab45cb472b5e8a1ad88d6d6e83f1c0  v0.0.1.tar.gz
``` 

Nonetheless, you should be able to reproduce the exact checksum above, if you want, because it's the same Git tag and the same source tarball on Github, unchanged between when I wrote this and when you read it.

I created this commit in my Tap: [`Define hello-homebrew-packaging Formula`](https://github.com/easoncxz/homebrew-tap/commit/db5e7b50dc280b1ffe3370ed64505c52ba34cc34).

Now, in an unrelated directory (perhaps even on a different machine), hopefully we can install this Formula using just Homebrew commands:

```
$ which hello-homebrew-packaging
hello-homebrew-packaging not found

$ brew install easoncxz/tap/hello-homebrew-packaging
Updating Homebrew...
...
... (loads of over Homebrew stuff) ...
...
==> Installing hello-homebrew-packaging from easoncxz/tap
==> Installing dependencies for easoncxz/tap/hello-homebrew-packaging: gcc@9
==> Installing easoncxz/tap/hello-homebrew-packaging dependency: gcc@9
==> Downloading https://homebrew.bintray.com/bottles/gcc-9.3.0_1.high_sierra.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/e5/e50b9cfee063619515a8f164485b3f730077f21b49b7bb30cc5a600ddf577a83
######################################################################## 100.0%
==> Pouring gcc-9.3.0_1.high_sierra.bottle.tar.gz
🍺  /usr/local/Cellar/gcc/9.3.0_1: 1,463 files, 289.7MB
==> Installing hello-homebrew-packaging from easoncxz/tap
==> Downloading https://github.com/easoncxz/hello-homebrew-packaging/archive/v0.0.1.tar.gz
==> Downloading from https://codeload.github.com/easoncxz/hello-homebrew-packaging/tar.gz/v0.0.1
######################################################################## 100.0%
==> ./build.sh
🍺  /usr/local/Cellar/hello-homebrew-packaging/0.0.1: 3 files, 9.7KB, built in 5 seconds
```

Indeed it worked! So now we see that our app has been installed into our Homebrew system:

```
$ which hello-homebrew-packaging
/usr/local/bin/hello-homebrew-packaging

$ hello-homebrew-packaging
Hello Homebrew packaging! (version: 0.0.1)

$ brew uninstall hello-homebrew-packaging
Uninstalling /usr/local/Cellar/hello-homebrew-packaging/0.0.1... (3 files, 9.7KB)

$ which hello-homebrew-packaging
hello-homebrew-packaging not found
```

At this point, it has become fairly clear how to hook in to Homebrew's packaging system. We could just stop here, but some very real problems remain:

- Should I need to manually download source tarballs from Github, calculate checksums, checkout my Tap repo, manually edit the Formula file, commit the changes, `git push` to the Tap repo, every single time I want to release a new version of my app? This is very tiresome.
- Should users of my app, despite having the convenience of installing my app through Homebrew, be expected to have the entire compiler toolchain (specific to only my app and no other software) installed onto their local system? This is a lot of ask for; it would demand the user to have enough disk space, ample internet data, willingness to let the Formulae needed for the development of my app be installed on her system, and crucially: the user would potentially need to wait for a long time as my app compiles.

Let's solve these problems one by one.