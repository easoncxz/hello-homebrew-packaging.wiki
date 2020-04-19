> In the previous episode, [Step 2: Publishing as a source-only package][step-2], we've managed to deliver our app to our users in source-only form. In this article, I'm going to walk through the creation of pre-built packages of our app.

On this page:

- [State of Homebrew documentation](#state-of-homebrew-documentation)
- [Set up Bintray](#set-up-bintray)
- [Studying existing official Bottle tarballs](#studying-existing-official-bottle-tarballs)
- [Creating Bottle tarballs](#creating-bottle-tarballs)
- [Adding the Bottle to our Formula file](#adding-the-bottle-to-our-formula-file)
- [Installing from Bottle](#installing-from-bottle)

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
$ curl -sL https://bintray.com/homebrew/bottles/download_file\?file_path\=hello-2.10.catalina.bottle.tar.gz | sha256sum
449de5ea35d0e9431f367f1bb34392e450f6853cdccdc6bd04e6ad6471904ddb  -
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

Then I run `brew edit` and try deleting all the `sha256` lines: (I know the local Tap is a cloned Git repo, so whatever I do, I'll be able to undo by using Git)

```diff
diff --git a/Formula/hello.rb b/Formula/hello.rb
index 472c6362a1..66ddcfcb34 100644
--- a/Formula/hello.rb
+++ b/Formula/hello.rb
@@ -6,13 +6,6 @@ class Hello < Formula

   bottle do
     cellar :any_skip_relocation
-    sha256 "449de5ea35d0e9431f367f1bb34392e450f6853cdccdc6bd04e6ad6471904ddb" => :catalina
-    sha256 "f9d6285eafa4317c5a653bd02832bdabe4df9f6b18702274d551b28cc45d8b23" => :mojave
-    sha256 "1b66790d42664fe95d44f56d2c82db7ea2ce03e01bda0c8e9932f3b768342c7b" => :high_sierra
-    sha256 "9691f91e7c6897d525b76f5910144e0ed0adcb8bd8f7bb155f29fd431d8ff431" => :sierra
-    sha256 "54ac46b692fcca2abe77aeeca41976172a2dc24a6762f84a47fabcaba336df89" => :el_capitan
-    sha256 "f81a305402e8f8b6cf11a17dac81f604b6f48d940909886a6733cf4f6a64c05f" => :yosemite
-    sha256 "c80495cb6d1ad8f2c3a64c22c9dcee9d0117ca25fa6426f20a6acca275cd6c56" => :mavericks
   end

   conflicts_with "perkeep", :because => "both install `hello` binaries"
```

Now if we run `brew install` again:

```
$ brew install hello
==> Downloading https://ftp.gnu.org/gnu/hello/hello-2.10.tar.gz
######################################################################## 100.0%
==> ./configure --prefix=/usr/local/Cellar/hello/2.10
==> make install
🍺  /usr/local/Cellar/hello/2.10: 11 files, 125.3KB, built in 1 minute

$ brew uninstall hello
Uninstalling /usr/local/Cellar/hello/2.10... (11 files, 125.3KB)
```

That looks different! Instead of seeing mention of `.bottle.tar.gz`, I see the source tarball from `gnu.org` being downloaded, and `./configure` and `make install` showing up.

By looking at the output at `brew edit --verbose hello`, I was able to find the path to my local Tap clone (which is a Git repo), and undo my edits. It turns out the edits are not committed, and shows up as red "unstaged" files in Git. Undoing the edit is easy:

```
$ pushd /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/

$ git status --short
 M Formula/hello.rb

$ git checkout -f

$ git status --short

$ popd
```

Running `brew edit` again confirms that our undo was successful; `hello` regains all its Bottle definitions again.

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
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz

nothing added to commit but untracked files present (use "git add" to track)
```

Its SHA256 checksum also matches the `brew install --build-bottle` output:

```
$ sha256sum hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz
82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475  hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz
```

However, the filename doesn't look like it fits the convention displayed by official Bottle tarballs. In particular, there's that strange `--` in the middle. (I saw a hint of there being [some backstory about it][minus-minus], but I didn't dig too deep into it.)

After reading various documentation like `brew bottle --help`, lots of experimenting with putting various values into Formula files, uploading various files onto Bintray, and trying various `brew install [--build-bottle]` commands, I figured out that you were supposed to look at another output, from `brew bottle --json`:

```
$ brew bottle --json easoncxz/tap/hello-homebrew-packaging
==> Determining easoncxz/tap/hello-homebrew-packaging bottle rebuild...
==> Bottling hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz...
./hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz
  bottle do
    root_url "https://homebrew.bintray.com/bottles-tap"
    cellar :any_skip_relocation
    sha256 "82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475" => :high_sierra
  end

$ git status --short
?? hello-homebrew-packaging--0.0.1.high_sierra.bottle.json
?? hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz
```

`hello-homebrew-packaging--0.0.1.high_sierra.bottle.json`:

```json
{
  "easoncxz/tap/hello-homebrew-packaging": {
    "formula": {
      "pkg_version": "0.0.1",
      "path": "Library/Taps/easoncxz/homebrew-tap/Formula/hello-homebrew-packaging.rb"
    },
    "bottle": {
      "root_url": "https://homebrew.bintray.com/bottles-tap",
      "prefix": "/usr/local",
      "cellar": "any_skip_relocation",
      "rebuild": 0,
      "tags": {
        "high_sierra": {
          "filename": "hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz",
          "local_filename": "hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz",
          "sha256": "82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475"
        }
      }
    },
    "bintray": {
      "package": "hello-homebrew-packaging",
      "repository": "bottles-tap"
    }
  }
}
```

In particular, there's an interesting pair of two filenames related to what seems to be the same file:

```json
{
  "filename": "hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz",
  "local_filename": "hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz",
  "sha256": "82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475"
}
```

Taking the hint, I renamed my only `.bottle.tar.gz` file on-disk according to filenames written in the `.bottle.json` file: I rename my original file with the `--` filename (`"local_filename"`) to the other filename (`"filename"`):

```
$ mv hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz

$ sha256sum hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz
82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475  hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz
```

Then I upload the `.bottle.tar.gz` file with its new name, namely `hello-homebrew-packaging--0.0.1.high_sierra.bottle.tar.gz`, to Bintray, by using Bintray's web UI.

First I needed to click "New Version" to create a new Bintray Version (I called it `v0.0.1`); afterwards, I clicked on the Version number in the breadcrumbs/path label, and ended up on some familiar View Version page that looks like this: ![image](https://user-images.githubusercontent.com/1837369/79687638-cd5aa400-829c-11ea-8d9d-76523e8ec37e.png)

Then I proceed to upload my only `.bottle.tar.gz` file (with its new filename) to Bintray, under the `homebrew-bottles` Bintray Repository, the `hello-homebrew-packaging` Bintray Package, and the `v0.0.1` Bintray Version. A little toast UI says:

```
Notice: You have 1 unpublished item(s) for this version (expiring in 6 days and 22 hours) Discard | Publish
```

So I click `Publish`. Now it appears that the file is available for download. On the [Version page](https://bintray.com/easoncxz/homebrew-bottles/hello-homebrew-packaging/v0.0.1?sort=&order=#files), one file is listed:

[`hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz`](https://bintray.com/easoncxz/homebrew-bottles/download_file?file_path=hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz)

Indeed, downloading it and running sha256sum gives the correct checksum:

```
$ curl -L https://bintray.com/easoncxz/homebrew-bottles/download_file\?file_path\=hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz | sha256sum
82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475  -
```

There's also a link that gives a really crude HTML view of all files across all Versions across all Packages for the same Bintray Repository: <https://dl.bintray.com/easoncxz/homebrew-bottles/>. On that page, we can see the files we're looking for, namely `hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz`. Upon inspection, this is indeed the same file:

```
$ curl -sL https://dl.bintray.com/easoncxz/homebrew-bottles/hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz | sha256sum
82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475  -
```

Looks like that `.bottle.tar.gz` file at `dl.bintray.com` should work.

> Sidenote: since this Bottle tarball is built on my local machine, every run of `brew install --build-bottle` will cause the `.bottle.tar.gz` returned by `brew bottle` to be a different file. The particular SHA256 checksum above for the Bottle tarball is not reproducible, by you or by myself.

# Adding the Bottle to our Formula file

So let's fill in the other side of the link. We've managed to create a Bottle tarball and upload it to Bintray. Now let's head over to our Tap repo, modify our Formula file by pointing to the Bottle tarball on Bintray.

I'm going to imitate the stdout output of `brew bottle`, but substitute the Bintray Subject from `homebrew` to `easoncxz` and the Bintray Repository from `bottles-tap` to `homebrew-bottles` so that it matches my Bintray setup. I also just took the `cellar :any_skip_relocation`; from some brief Googling, this seems to be suitable.

Overall, here is the [change to `Formula/hello-homebrew-packaging.rb`](https://github.com/easoncxz/homebrew-tap/commit/339045e0f07c6b6bdb626ea9cd62ff9db5ec302a):

```diff
diff --git a/Formula/hello-homebrew-packaging.rb b/Formula/hello-homebrew-packaging.rb
index 64d85c8..21080ba 100644
--- a/Formula/hello-homebrew-packaging.rb
+++ b/Formula/hello-homebrew-packaging.rb
@@ -4,6 +4,11 @@ class HelloHomebrewPackaging < Formula
   url("https://github.com/easoncxz/hello-homebrew-packaging/archive/v0.0.1.tar.gz")
   sha256("520c20c76b3530a3cc01c565c28d70bb54ab45cb472b5e8a1ad88d6d6e83f1c0")
   depends_on("gcc@9" => :build)
+  bottle do
+    root_url "https://dl.bintray.com/easoncxz/homebrew-bottles"
+    cellar :any_skip_relocation
+    sha256 "82266ac55cad50506dcb56c93e51e9d379a546e988f0e4263a650976a04da475" => :high_sierra
+  end
   def install
     system("./build.sh")
     bin.install("bin/hello-homebrew-packaging")
```

So we `git add`, `git commit`, and `git push` to our Tap repo.

# Installing from Bottle

With our new Formula definition that includes a Bottle, let's update our local Tap clone and try installing.

```
$ brew untap easoncxz/tap
Untapping easoncxz/tap...
Untapped 3 formulae (31 files, 102.1KB).

$ brew tap easoncxz/tap
Updating Homebrew...
...
... (Homebrew stuff) ...
...
==> Tapping easoncxz/tap
Cloning into '/usr/local/Homebrew/Library/Taps/easoncxz/homebrew-tap'...
remote: Enumerating objects: 123, done.
remote: Counting objects: 100% (123/123), done.
remote: Compressing objects: 100% (85/85), done.
remote: Total 192 (delta 57), reused 93 (delta 29), pack-reused 69
Receiving objects: 100% (192/192), 34.83 KiB | 191.00 KiB/s, done.
Resolving deltas: 100% (74/74), done.
Tapped 3 formulae (30 files, 101.9KB).

$ brew install easoncxz/tap/hello-homebrew-packaging
Updating Homebrew...
...
... (Homebrew stuff) ...
...
==> Installing hello-homebrew-packaging from easoncxz/tap
==> Downloading https://dl.bintray.com/easoncxz/homebrew-bottles/hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz
######################################################################## 100.0%
==> Pouring hello-homebrew-packaging-0.0.1.high_sierra.bottle.tar.gz
🍺  /usr/local/Cellar/hello-homebrew-packaging/0.0.1: 3 files, 9.6KB
```

That's excellent! We see `.bottle.tar.gz` mentioned, we seeing the phrase "Pouring", and we see no occurrence of of the source tarball (with `v0.0.1.tar.gz`) or `build.sh` mentioned. This is a success!

At this point, we've successfully published a pre-built Bottle, available to our users. In summary, we needed to:

- Run `brew install --build-bottle` and `brew bottle --json` to obtain a `.bottle.tar.gz` file, the Bottle tarball.
- Upload the `.bottle.tar.gz` Bottle tarball to Bintray.
- Update the `.rb` Formula file in our Tap Git repo, to add a reference to the Bottle tarball we've just uploaded to Bintray.

If we do so, it appears that when our users run `brew install` on our app, their Homebrew system will download the pre-built Bottle for them.

This is a success. But again, some problems remain:

- This unwieldy process of adding a Bottle to an existing version of our Formula is manual and tedious, just like the process of releasing a new version in source-tarball form in [Step 2][step-2].
- More crucially, there doesn't appear to be any cross-compilation facilities handy. Since I'm on `high_sierra`, it appears that I can only build Bottles for users who are also on `high_sierra`. What about everyone else who has already upgraded to newer version of macOS, like `mojave` and `catalina`, or those still on older versions? Do we just ignore these other users?

We'll solve these problems in the next steps.

> Continue reading: [Step 4: Automating the process][step-4]

[minus-minus]: https://github.com/Homebrew/brew/issues/4740
[bottle]: https://docs.brew.sh/Bottles
[test-bot]: https://docs.brew.sh/Brew-Test-Bot
[step-2]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package
[step-4]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-4:-Automating-the-process