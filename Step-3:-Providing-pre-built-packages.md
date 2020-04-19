> In the previous episode, [Step 2: Publishing as a source-only package][step-2], we've managed to deliver our app to our users in source-only form. In this article, I'm going to walk through the creation of pre-built packages of our app.

Last time we're left with two problems:

- The hassle of manually performing many deployment steps, and
- The burden on our users to compile and build our app from source.

Personally, I see the second problem as more severe: it is up to me to tolerate the hassle of, and be careful to not make mistakes in, the release procedure of my app, but my users have to suffer if it's complicated for them to use my software. Therefore, let's solve this problem first, and worry about automation later.

[step-2]: https://github.com/easoncxz/hello-homebrew-packaging/wiki/Step-2:-Publishing-as-a-source-only-package