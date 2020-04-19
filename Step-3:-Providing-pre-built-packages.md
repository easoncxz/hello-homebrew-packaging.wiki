> In the previous episode, [Step 2: Publishing as a source-only package][step-2], we've managed to deliver our app to our users in source-only form. In this article, I'm going to walk through the creation of pre-built packages of our app.

Last time we're left with two problems:

- The hassle of manually performing many deployment steps, and
- The burden on our users to compile and build our app from source.

Personally, I see the second problem as more severe: it is up to me to tolerate the hassle of, and be careful to not make mistakes in, the release procedure of my app, but my users have to suffer if it's complicated for them to use my software. Therefore, let's solve this problem first, and worry about automation later.

# Documentation

In Homebrew terminology, a pre-built binary package is called a [_Bottle_][bottle]. Homebrew's official documentation about how to build Bottles is, in my opinion, incredibly sparse. The docs only mention what the idea of a Bottle is, mentions several `brew` commands without any claims of what happens (e.g. Are there any differences in how a Formula is installed into my system if I run that different `brew install` command? What files are produced by this other command? Why are there no worked examples?). The docs keep mentioning this "[Brew Test Bot][test-bot]", but again, there's hardly any documentation on it either. They mention a Jenkins configuration where they use Brew Test Bot to continuously build all Homebrew Core Formulae, but I was also unable to find how exactly they set up Jenkins to run this `brew test-bot` command.

A summary of key pieces of information from the docs:

- There's a `brew install --build-bottles <formula>` command.
- There's a `brew bottle <formula>` command.
- There's a `brew test-bot <formula>` extension command running on official Homebrew CI servers.
- Homebrew Core's Formulae are defined in the Tap at: <https://github.com/homebrew/homebrew-core>
- Homebrew Core's Bottles are stored in a Bintray repo, which after some cross-comparison I figured out to be: <https://bintray.com/homebrew/bottles>

In the end, I managed to get things working by piecing together information from all sorts of unofficial sources and from experimentation.

[bottle]: https://docs.brew.sh/Bottles
[test-bot]: https://docs.brew.sh/Brew-Test-Bot
[step-2]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package
