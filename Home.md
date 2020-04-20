This repository is an example of creating a piece of software and publishing it to the world using Mac Homebrew.

We start from a blank Git repo (this repo) with no software or configuration whatsoever. By using Mac Homebrew, Travis CI, Github Actions, Bintray, and the [homebrew_automation](https://github.com/easoncxz/homebrew-automation) Gem which I authored, we aim for a situation where our users are able to use `brew install easoncxz/tap/hello-homebrew-packaging` to install this app, where a pre-built binary of each version of this app will automatically be built and published upon creation of every new Git tag pushed to this Github repo. The idea is that once I set this deployment pipeline up,

- I can focus on writing my software, and not need to worry about packaging or how to release new versions of it again, and
- My users will be able to upgrade to newer versions of my app by using the usual Homebrew commands they already know, and also not need to compile my app on their machine, since my app could potentially require lots of compilers and build tools to run and take a lot of time, internet download traffic, and disk space.

This series of Wiki articles is a step-by-step explanation of what I did to reach these goals, by using the little software program in this repo as a demo. Rather than just tell you what to do, I'll explain more about how I figured things out. Let's dive right in!

- [Step 1: Creating the app](https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-1:-Creating-the-app)
- [Step 2: Publishing as a source-only package](https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package)
- [Step 3: Providing pre-built packages](https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-3:-Providing-pre-built-packages)
- [Step 4: Automating the process](https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-4:-Automating-the-process)
- [Step 5: Building and releasing from CI](https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-5:-Building-and-releasing-from-CI)