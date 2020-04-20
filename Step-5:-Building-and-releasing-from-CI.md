> In the previous episode, [Step 4: Automating the process][step-4], we were able to get mostly-there with our deployment goals. In this article, let's look at CI.

We're pretty happy with our release procedure so far: just `git tag`, `git push`, and two no-argument shell scripts are all that is needed to ship a new version. Last time we realised we have two problems left:

- It'd be nice to put the shell script logic onto CI.
- We should provide pre-built packages for more users if possible.

If you think a bit about these two problems, you should realise that there's a solution for both of them simultaneously: if we can run CI servers on different OS versions, build Bottles from each one, and somehow collect all those Bottles together, then both problems are solved. That's indeed what I have done, and what this article is about.

# Investigation in CI providers

Continuous integration and continuous delivery ("CI/CD") has been a thing for quite a few years by now, and there seem to be loads of different CI provider options on the market: Jenkins, JetBrains TeamCity, Atlassian Bamboo, Travis CI, Circle CI, ... There's a [Wikipedia page][ci-list] that lists a tonne of different CI options. I'm looking for several criteria:

- Self-hosted CI software defeats the purpose of trying to run code on an OS that I don't have.
- For the same reason, I really want macOS CI runners.
- I'd like it to be free if possible.

The options I'm left with seem to be:

- Travis CI: they have macOS build servers, [as documented][travis-macos].
- Github Actions: they also have macOS build servers, [also documented][github-macos].

(When I'm writing this article, I also found [AppVeyor](https://www.appveyor.com/), who seem to also provide free macOS runners. I haven't tried them out yet.)

Upon more careful inspection, I found myself in a funny situation: Travis CI currently provides only up to macOS 10.14 Mojave, while Github Actions provides only one version of macOS: macOS 10.15 Catalina. What this means is that, if I want to build Bottles for macOS 10.13, 10.14, and 10.15, I'll need to use *two* CI services. [ugh!]

But worry not, it should all work. I've come up with this sequence diagram:

# Race condition!

[step-4]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-4:-Automating-the-process
[ci-list]: https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software
[github-macos]: https://help.github.com/en/actions/reference/virtual-environments-for-github-hosted-runners
[travis-macos]: https://docs.travis-ci.com/user/reference/osx/