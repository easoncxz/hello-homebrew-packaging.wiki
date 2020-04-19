> In the previous episode, [Step 2: Publishing as a source-only package][step-2], we've managed to deliver our app to our users in source-only form. In this article, I'm going to walk through the creation of pre-built packages of our app.

Last time we're left with two problems:

- The hassle of manually performing many deployment steps, and
- The burden on our users to compile and build our app from source.

Personally, I see the second problem as more severe: it is up to me to tolerate the hassle of, and be careful to not make mistakes in, the release procedure of my app, but my users have to suffer if it's complicated for them to use my software. Therefore, let's solve this problem first, and worry about automation later.

# State of Homebrew documentation

In Homebrew terminology, a pre-built binary package is called a [_Bottle_][bottle]. Homebrew's official documentation about how to build Bottles is, in my opinion, incredibly sparse. The docs only mention what the idea of a Bottle is, mentions several `brew` commands without any claims of what happens (e.g. Are there any differences in how a Formula is installed into my system if I run that different `brew install` command? What files are produced by this other command? Why are there no worked examples?). The docs keep mentioning this "[Brew Test Bot][test-bot]", but again, there's hardly any documentation on it either. They mention a Jenkins configuration where they use Brew Test Bot to continuously build all Homebrew Core Formulae, but I was also unable to find how exactly they set up Jenkins to run this `brew test-bot` command.

A summary of key pieces of information from the docs:

- There's a `brew install --build-bottles <formula>` command.
- There's a `brew bottle <formula>` command.
- There's a `brew test-bot <formula>` extension command running on official Homebrew CI servers.
- Homebrew Core's Formulae are defined in the Tap at: <https://github.com/homebrew/homebrew-core>
- Homebrew Core's Bottles are stored in a Bintray repo, which after some cross-comparison I figured out to be: <https://bintray.com/homebrew/bottles>
- A Bottle seem to be specific to a version of macOS, because macOS version names appear in the filenames of officially-built Bottles in Homebrew's Bintray repo. (For example, see the [Bottles for GNU Hello](https://bintray.com/homebrew/bottles/hello#files), which include a file named `hello-2.10.high_sierra.bottle.tar.gz`.)

In the end, I managed to get things working by piecing together information from all sorts of unofficial sources and from experimentation.

# Set up Bintray

First let's set up everything needed on the Bintray side. Registering for an account is free, so go ahead and do that. Bintray introduces its own terminology:

- Subject: this seems to refer to a user or an organisation. In Homebrew's official Bintray setup, their Subject seems to be "homebrew": <https://bintray.com/homebrew/>
- Repository: roughly corresponds one-to-one to a Homebrew Tap. Homebrew's Bintray Repository for Bottles in their Core Tap is: <https://bintray.com/homebrew/bottles>
- Package: corresponds one-to-one with Homebrew Formulae.
- Version: a first-class concept somehow, with corresponding REST API endpoints.

Each Subject can have many Repositories. Each Repository can have many Packages. Each Package can have many Versions. Each Version can hold multiple uploaded files.

I registered for a Bintray user called [`easoncxz`](https://bintray.com/easoncxz), and created a Bintray Repository called [`homebrew-bottles`](https://bintray.com/easoncxz/homebrew-bottles). I think these steps only need to happen once, across multiple Formulae I might want to publish later. Then, I obtain a Bintray _API Key_ by going to "Edit Profile" on Bintray:

![Bintray API Key generation view](https://user-images.githubusercontent.com/1837369/79686514-0858d980-8295-11ea-9bec-b765e2f0decb.png)

I then continue to create a Bintray Package named [`hello-homebrew-packaging`](https://bintray.com/easoncxz/homebrew-bottles/hello-homebrew-packaging):

![Button to create Bintray package](https://user-images.githubusercontent.com/1837369/79686562-6d143400-8295-11ea-9ef5-157251ad03a3.png)

# Studying existing official Bottle tarballs

From Homebrew's official Bintray Repository, it seems like Bottles exist in the form of `.bottle.tar.gz` files, whose SHA256 checksums are mentioned in Formula `.rb` files in the Tap repo.

For example, again see the GNU Hello package. On Bintray, we can see that for [its Bintray Package](https://bintray.com/homebrew/bottles/hello#files), there is this file (clicking will download the file): [hello-2.10.catalina.bottle.tar.gz](https://bintray.com/homebrew/bottles/download_file?file_path=hello-2.10.catalina.bottle.tar.gz). I download this file and calculate its SHA256 checksum:

```
$ curl -o hello-2.10.catalina.bottle.tar.gz -L https://bintray.com/homebrew/bottles/download_file\?file_path\=hello-2.10.catalina.bottle.tar.gz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100 45376  100 45376    0     0  22754      0  0:00:01  0:00:01 --:--:--  136k

$ sha256sum hello-2.10.catalina.bottle.tar.gz
449de5ea35d0e9431f367f1bb34392e450f6853cdccdc6bd04e6ad6471904ddb  hello-2.10.catalina.bottle.tar.gz
```

Looking at [`Formula/hello.rb`](https://github.com/Homebrew/homebrew-core/blob/6b326209a38126bf687d928f13812644ea64333d/Formula/hello.rb) on `homebrew/homebre-core`'s master branch as of now, we see `Formula/hello.rb` has:

```ruby
class Hello < Formula
  desc "Program providing model for GNU coding standards and practices"
  homepage "https://www.gnu.org/software/hello/"
  url "https://ftp.gnu.org/gnu/hello/hello-2.10.tar.gz"
  sha256 "31e066137a962676e89f69d1b65382de95a7ef7d914b8cb956f41ea72e0f516b"

  bottle do
    cellar :any_skip_relocation
    sha256 "449de5ea35d0e9431f367f1bb34392e450f6853cdccdc6bd04e6ad6471904ddb" => :catalina
    sha256 "f9d6285eafa4317c5a653bd02832bdabe4df9f6b18702274d551b28cc45d8b23" => :mojave
    sha256 "1b66790d42664fe95d44f56d2c82db7ea2ce03e01bda0c8e9932f3b768342c7b" => :high_sierra
    sha256 "9691f91e7c6897d525b76f5910144e0ed0adcb8bd8f7bb155f29fd431d8ff431" => :sierra
    sha256 "54ac46b692fcca2abe77aeeca41976172a2dc24a6762f84a47fabcaba336df89" => :el_capitan
    sha256 "f81a305402e8f8b6cf11a17dac81f604b6f48d940909886a6733cf4f6a64c05f" => :yosemite
    sha256 "c80495cb6d1ad8f2c3a64c22c9dcee9d0117ca25fa6426f20a6acca275cd6c56" => :mavericks
  end

  # .... redacted ...
end
```

And indeed, we see `449de5ea35d0e9431f367f1bb34392e450f6853cdccdc6bd04e6ad6471904ddb` is in there, on the line that says `=> :catalina`.

It appears that this `bottle do` section in the `.rb` file is the crucial bit that signals to the `brew` command that, instead of building from source, some `.bottle.tar.gz` should be downloaded and just extracted instead. After some experimentation by using the `brew edit` command, deleting all the `sha256` lines in the Formula's `bottle do` block for my macOS version, then running `brew install hello`, I get some different output.

Before I `brew edit`:

```
$ brew install hello
Updating Homebrew...
==> Downloading https://homebrew.bintray.com/bottles/hello-2.10.high_sierra.bottle.tar.gz
######################################################################## 100.0%
==> Pouring hello-2.10.high_sierra.bottle.tar.gz
🍺  /usr/local/Cellar/hello/2.10: 10 files, 124.4KB

$ brew uninstall hello
```

After I run `brew edit` and delete all the `sha256` lines:

```
$ brew install hello
==> Downloading https://ftp.gnu.org/gnu/hello/hello-2.10.tar.gz
######################################################################## 100.0%
==> ./configure --prefix=/usr/local/Cellar/hello/2.10
==> make install
🍺  /usr/local/Cellar/hello/2.10: 11 files, 125.3KB, built in 1 minute
```

That looks different! Instead of seeing mention of `.bottle.tar.gz`, I see the source tarball from `gnu.org` being downloaded, and `./configure` and `make install` showing up. Let's uninstall the Formula:

```
$ brew uninstall hello
Uninstalling /usr/local/Cellar/hello/2.10... (11 files, 125.3KB)
```

And by looking at the output at `brew edit --verbose hello`, I was able to find the path to my local Tap clone (which is a Git repo), and undo my edits. It turns out the edits are not committed, and shows up as red "unstaged" files in Git. Undoing the edit is easy:

```
$ pushd /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/
$ git status --short
 M Formula/hello.rb
$ git checkout -f
$ git status --short
$
$ popd
```

Running `brew edit` again confirms that our undo was successful; `hello` retrieves all its Bottle definitions again.

It has now become clear how to set up a Bottle definition once we have a `.bottle.tar.gz` file: just upload to Bintray at the right place, and add a clause to our Formula file. The remaining question is: how do we create this Bottle tarball in the first place?

# Creating Bottle tarballs

There are only so many tools at hand, and the tools we haven't tried so far include:

- The `brew install --build-bottle` command.
- The `brew bottle` command.

So let's try those. We can `brew install` from our Tap, since we've already set it up from [Step 2][step-2].

[step-2]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package

```
$ brew install --build-bottle easoncxz/tap/hello-homebrew-packaging
Updating Homebrew...
...
... ( a bunch of stuff ) ...
...
==> Installing hello-homebrew-packaging from easoncxz/tap
==> Downloading https://github.com/easoncxz/hello-homebrew-packaging/archive/v0.0.1.tar.gz
Already downloaded: /Users/eason/Library/Caches/Homebrew/downloads/47781f25899d66354ec5eeaac81f52d391fe31793526ed78b7695a848debc32a--hello-homebrew-packaging-0.0.1.tar.gz
==> ./build.sh
==> Not running post_install as we're building a bottle
You can run it manually using `brew postinstall easoncxz/tap/hello-homebrew-packaging`
🍺  /usr/local/Cellar/hello-homebrew-packaging/0.0.1: 3 files, 9.7KB, built in 4 seconds

$ hello-homebrew-packaging
Hello Homebrew packaging! (version: 0.0.1)
```

Promising! At least this command seem to be doing _something_ about building bottles. However, nothing seems to have happened in the current working directory:

```
$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

Well, let's just try running the other command and see what happens.

```
$ brew bottle easoncxz/tap/hello-homebrew-packaging
==> Determining easoncxz/tap/hello-homebrew-packaging bottle rebuild...
==> Bottling hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz...
./hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz
  bottle do
    root_url "https://homebrew.bintray.com/bottles-tap"
    cellar :any_skip_relocation
    sha256 "82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475" => :high_sierra
  end
```

This looks extremely relevant, since there's some familiar syntax here, with that `bottle do` block. A file also showed up in the current working directory:

```
```

[bottle]: https://docs.brew.sh/Bottles
[test-bot]: https://docs.brew.sh/Brew-Test-Bot
[step-2]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package
