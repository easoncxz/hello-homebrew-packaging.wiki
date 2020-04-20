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

But worry not, it should all work.

# Race condition!

When a tag gets pushed to this repo, both Github Actions and Travis CI can start running a build. I'll set them both up to run the same builds: to first `bottle-and-upload`, then `gather-and-publish`.

The two runs of `bottle-and-upload` will both try to upload to Bintray, but they will be independent: each build server will upload a different file. No conflict is created, since I won't set up two build servers of the same macOS version. (Even if I do, the later of two runs of `bottle-and-upload` will just discard the newly-built Bottle if there already exists a Bottle for that app version and that macOS version.)

The two runs of `gather-and-publish` are in a race condition: both will try to modify the Formula file in the Tap, and one of them will end up doing the modification first. This is fine, because `gather-and-publish` is kind of idempotent: it doesn't hurt to do a second run of `gather-and-publish` for the same version of the app. The second run will just add whatever newly-found Bottles alongside the existing Bottles for that version. (All Bottles will be wiped out if the source tarball has a version newer than the Bottles.)

When both CI runs are successfully completed, we should see a Formula file in our Tap that has the source tarball of the new version of our app, alongside Bottles built for various versions of macOS.

[step-4]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-4:-Automating-the-process
[ci-list]: https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software
[github-macos]: https://help.github.com/en/actions/reference/virtual-environments-for-github-hosted-runners
[travis-macos]: https://docs.travis-ci.com/user/reference/osx/