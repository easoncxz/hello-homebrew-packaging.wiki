> In the previous episode, [Step 3: Providing pre-built packages][step-3], we finally managed to deliver our app as a pre-built package to our users. In this article, I'll explain what I did to automate the process for myself.

So far, we've been able to achieve the following:

- Let our users install our app by running a command like `brew install easoncxz/tap/hello-homebrew-packaging`.
- Save our users the need to compile our app on their machine (if they run the same version of macOS as us).

To automate the steps needed to do the above is not an exploratory task, but rather more just grunt work and dealing with details. If we look at the range of different things we need to do:

- Edit Formula files, which are Ruby source code files with specific content.
- Run Git commands like `git commit` on the Tap repo.
- Push Git commits to the Tap repo.
- Run `brew` commands, to build Bottles.
- Interact with Bintray to upload Bottle files.

Perhaps the most challenging part of the above is around the Formula files. Are we going to use a full-fledged Ruby parser? --- It turns out there is indeed a parser, in Ruby itself even, which I tried out and appears to be easy enough to use: [`whitequark/parser`](https://github.com/whitequark/parser). So that overcomes the most risky technical difficulty; the rest is just reading lots of docs and piecing together the bits.

## Resources

Since we're interfacing with Github and Bintray, we'll need API keys for both of these services.

- For Github: It's up to you whether you [declare a full-fledged OAuth app](https://developer.github.com/apps/building-oauth-apps/) or just use a [personal token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line).
- For Bintray: the docs are a bit messy, but deep in the page they talk about how to use curl to upload files, they show you how to get your API key: <https://www.jfrog.com/confluence/display/BT/Uploading#Uploading-GettingyourAPIKey>

How to use a Github OAuth API key, rather than your usual SSH key, as authentication to pull and push to a repo, is discussed all over the internet, e.g. at [Github's blog](https://github.blog/2012-09-21-easier-builds-and-deployments-using-git-over-https-and-oauth/), but I couldn't find the official docs for this. The syntax looks like this:

```
git clone https://<token>@github.com/owner/repo.git

# or

git clone https://<token>:x-oauth-basic@github.com/owner/repo.git
```

I've written out the automation as Ruby code, using the Ruby parser I found above, and "shelling-out" to the `brew` and `git` commands for many things using Ruby's [`system`](https://ruby-doc.org/core-2.6.5/Kernel.html#method-i-system) method.

The result is the [`homebrew_automation`](https://github.com/easoncxz/homebrew-automation) Gem. I've written documentation covering e.g. its CLI interface, so head over to read it if you want. In this repo, commit [`3cc1b0d`](https://github.com/easoncxz/hello-homebrew-packaging/commit/3cc1b0dc527e3a0be1fe61bd9394e2d07422b094) is how I put this Gem to use. Specifically, the process of releasing a new version of `hello-homebrew-packaging` is as follows.

## Steps to release a new version of our app

1. Write code for the app. Commit the code, push to Github, and also push a tag to Github.
2. Run `./automation/bottle-and-upload.sh`. If this is successful, we'll see a new file uploaded to Bintray (but the Tap repo is unchanged). Our users are not yet aware we're releasing a new version.
3. Run `./automation/gather-and-publish.sh`. It looks through Bintray to find all Bottle files related to the version of interest, and updates the Formula file in the Tap repo by doing two things in one go:
    1. adding a new source tarball URL, thereby effectively releasing a new version of our app to our users, and
    2. including Bottle references to Bintray, thereby effectively providing pre-built binaries alongside the new version.

If I were not interested in providing Bottles to my users (e.g. perhaps I have written my app in an interpreted language rather than a compiled language --- or something like that), I could skip `bottle-and-upload.sh` and go straight to `gather-and-publish.sh`. The "gather" step won't find any Bottles on Bintray (since we wouldn't have built any), but the "publish" part still updates the Formula file with a new source tarball version.

## Design

- [`automation/bottle-and-upload.sh`][bottle-and-upload] is a thin wrapper around the `homebrew_automation.rb bottle build-and-upload` command, to fill in some fixed details specific to me and to this app, and specify which version to release.
- [`automation/gather-and-publish.sh`][gather-and-publish] is a similar thin wrapper, but around another `homebrew_automation.rb` command: `bottle gather-and-publish`. Similar fixed information is provided to the Gem.

I've designed this setup along some fairly clear boundaries of responsibility and abstraction:

- The Gem, `homebrew_automation.rb` knows about the specific procedures and APIs of various services, like Homebrew, Bintray, and Github. It doesn't know anything about what app it's publishing versions of.
- The shell scripts in this repo, in `automation/`, fills in all the other information that's needed to do a release of this app. These would be specific to me, like my Github access token, or specific to this app, like the name of this repo.
- The shell scripts are then available for me to run if and when I want to make a release. While writing this article, I was trying them out, and (unlike various other things discussed in these articles) it worked the first time.

Both operations are more-or-less idempotent. That is, it's always safe to run the same operation again, and run them on different machines, so long as the CLI arguments (including the source version) are correct and stay the same.

- If we run `bottle-and-upload`, and a Bottle would clash with an already-existing one on Bintray, the newly-built Bottle would just be discarded. I could also write `homebrew_automation` in a way that overwrites the Bottle with a new one.
- If we run `gather-and-publish` for some version of our app when the current version in the Tap repo on Github is already that version, and all the Bottles we now found on Bintray have already been listed in the Formula, then an empty commit is pushed to the Tap repo, and everything works the same as before.

## Review

Up to this point, we've achieved really close to everything we wanted!

- Simple `brew install easoncxz/tap/<blah blah>` command for our users to install our app.
- Our users will be provided with pre-built packages, saving them time and other resources.
- The process of making a new release is as simple as pushing a tag and running two shell scripts.

There remains a convenience issue and a more serious issue:

- The inconvenience: Perhaps we can get some form of continuous integration to do the releasing for us automatically after we push the tag?
- The more serious problem: we still haven't dealt with the problem of cross-compilation and OS versions. Our users on macOS versions different from my machine still don't have pre-built packages.

We'll deal with these small remaining problems in the next step.

> Continue reading: [Step 5: Building and releasing from CI](https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-5:-Building-and-releasing-from-CI).

[bottle-and-upload]: https://github.com/easoncxz/hello-homebrew-packaging/blob/3cc1b0dc527e3a0be1fe61bd9394e2d07422b094/automation/bottle-and-upload.sh
[gather-and-publish]: https://github.com/easoncxz/hello-homebrew-packaging/blob/3cc1b0dc527e3a0be1fe61bd9394e2d07422b094/automation/gather-and-publish.sh
[step-3]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-3:-Providing-pre-built-packages