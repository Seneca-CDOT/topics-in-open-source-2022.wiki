# Lab 3

## Due Date

Friday Sept 30 by Midnight.

## Overview

This week we are going to practice using git to manage multiple simultaneous changes in a single project, and use git merges.  To do this we'll continue to add some features to our SSG repos. This lab will help you practice the following:

- creating multiple branches to work on new features and fix bugs
- working on multiple code changes in parallel on separate topic branches
- adding features to existing code
- using `git merge` to do `fast-forward` and `three-way-recursive` merges
- fixing merge conflicts
- how to find and identify commits on GitHub

## Step 1. Pick your Features

You are going to make changes to your repo (i.e., you can work on your own code this week).  Pick 2 of the following features to add to your project:

1. Add an optional `-l`, `--lang`, and/or `\l` flag, which indicates the language to use when generating the [lang](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang) attribute on the root `<html>` element.  For example, `--lang fr` would mean that the HTML documents are in French, and would include `<html lang="fr">`, while `-l pt-BR` would mean the text is using Brazilian Portuguese: `<html lang="pt-BR">`.  By default, use `en-CA` for Canadian English.
1. Make sure that the program exits with appropriate error codes in all cases.  If there are no errors, exit with `0`.  Otherwise, exit with a non-zero exit code (e.g., `-1`).
1. Add support for inline `<code>` blocks.  In Markdown, enclosing text in a single backtick causes the text to HTML to get rendered as `<code>...text...</code>`.
1. Add support for a [horizontal rule](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/hr) in Markdown.  The Markdown `---` should get converted to an `<hr>` tag.
1. Pick another feature to implement of your own choosing.  Confirm that it's OK with your professor (it probably is).

In your project's GitHub repo, file Issues for each of the two features you want to add, and discuss the changes you will make in the Issue's descriptions.  Make sure the Issues are complete and detailed.

## Step 2. Create Topic Branches

For each of your chosen features, create a new topic branch.  For example, if you filed Issue #10 and Issue #11 you need to create 2 new topic branches off of `master` (or `main`, depending on what your default branch is):

```sh
# change master to main if that's your default branch
$ git checkout master
$ git checkout -b issue-10
$ git checkout -b issue-11
```

All work for Issue #10 should happen on the `issue-10` branch.  All work for Issue #11 should happen on the `issue-11 branch`.  None of your work should happen on `master`!  All work should be done on one of the **topic branches** you just made.

NOTE: you switch between your branches using `git checkout issue-10` or `git checkout issue-11` (use your branch names).  You can only switch branches if your working directory is **clean** (i.e., you committed any changes).

## Step 3. Implement Your Features

Throughout the week work on your two features.  You are free to discuss strategies and ideas with your classmates, but you must do your own work in the respective branches you created above (no pull requests this time, sorry!).

Your two features will likely involve modifying the same files and/or functions.  This is fine and to be expected.  Resist the desire to share any code between branches!  Keep all work for each feature in its own topic branch, and touch as little code as possible in each branch.  The less code you change, the easier it will be to merge everything later.

You can work on the features one after the other, or in parallel.  With software, it's common and often helpful to do more than one thing at a time: if you get stuck on one, you can switch to the other.

One of git's powers is to allow you to have many different versions of the same code all in existence at the same time.  This lets you quickly move back and forth between different projects on the same repository, without having to worry about losing your work.

Remember to `git add` and `git commit` as you go, and put all your commits on the correct branch.  Every change for Issue #10 goes on the issue-10 branch, etc.

## Step 4. Merge You First Feature Branch

When you have completed both features, and each branch contains the necessary code, it's time to **merge**.

We merge **into** a branch, so start by switching to your default branch (i.e., `master` or `main`) and merge the first feature branch (e.g., issue-10):

```sh
# change master to main if that's your default branch
$ git checkout master
$ git merge issue-10
```

This merge should go smoothly, and assuming you haven't changed anything on `master` since you created your topic branches, git will do a `fast-forward` merge.  Confirm that it did, using `git log`.  If it didn't, determine why not.

## Step 5. Merge You Second Feature Branch

After you've merged your first branch, it's time to merge the second (e.g., `issue-11`):

```sh
# change master to main if that's your default branch
$ git checkout master
$ git merge issue-11
```

This merge will likely require a `three-way recursive` merge, since git can't `fast-forward` your `master` branch.  You may also need to deal with merge conflicts.

Make sure you fix any/all merge conflicts before you complete the merge.  If you need help, ask on Slack.

When you're done, the `master` branch should contain the code for both feature branches, and both features should be working. Make sure your merges didn't break anything! 

Test, test, test, and test again.  Is the `master` branch still working?  Do you need to fix anything before going to the next step?  If so, commit to `master` to correct the problem(s).  Keep track of this, and discuss in your blog below.

## Step 6. Push your Master Branch to GitHub

Push your fully merged and tested `master` branch to GitHub:

```sh
# change master to main if that's your default branch
$ git push origin master
```

## Step 7. Close your Issues

Close your original issues, and provide a link in the comments to the merge commit on GitHub that closes the feature.  On GitHub the URL for a commit follows this format:

https://github.com/username/project-name/commit/commit-sha

For example, the `11a9e21d73df8cbd67db7163b42b30e052fbcca0` commit (which we can shorten to `11a9e21`) for this repo is at:

https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

When you close your issue, add a comment like this:

> Closed by https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

## Step 8. Write a Blog Post

Write a blog post about the process of working in parallel branches in your project.  In your post, include links to everything you discuss (e.g., the project repo, your issues, your merge commits).

Discuss what you did, the changes you made for your features, and the process of doing your merges.  What problems did you have?  What did you learn?  What would you do differently next time?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issues URLs | Merge Commit URLs |
|---------------|-------------------------|---------------|-------------------------------|
|Example Name   | https://example.com/blog/1 | [10](https://github.com/example/tool-name/issues/10), [11](https://github.com/example/tool-name/issues/11) | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca),|
| Piotr Drozd | https://dev.to/pdr0zd/open-source-lab-3-4ja4 | [10](https://github.com/P-DR0ZD/pdrozd-ssg/issues/10), [11](https://github.com/P-DR0ZD/pdrozd-ssg/issues/11) | [d13009a](https://github.com/P-DR0ZD/pdrozd-ssg/commit/d13009af5e1b1f691f4ea899442f4e87c20cd781), [3c86e7e](https://github.com/P-DR0ZD/pdrozd-ssg/commit/3c86e7efffb3627dc9f4ec0842005b974aa255c9)| 
| Wonkeun No | https://dev.to/genne23v/improving-a-bit-by-bit-3baf | [Issue-6](https://github.com/Genne23v/wk-ssg/issues/6), [Issue-7](https://github.com/Genne23v/wk-ssg/issues/7), [Issue-8](https://github.com/Genne23v/wk-ssg/issues/8) | [Issue-7 Merge](https://github.com/Genne23v/wk-ssg/commit/3bbcc025d4cd648c8d746cb6c09334d73b8701dd), [Issue-8 Merge](https://github.com/Genne23v/wk-ssg/commit/11d0738d4322dcf65874519e04235a0a29ca4ef3) |
|Tong Liu | https://dev.to/liutng/reflect-for-lab03-1lj7 |[10](https://github.com/liutng/SSGifier/issues/10),[11](https://github.com/liutng/SSGifier/issues/11)|[3d87e9e](https://github.com/liutng/SSGifier/commit/3d87e9e18756c0c8d3f2fd3579b5ac729da4d700), [1e9e752](https://github.com/liutng/SSGifier/commit/1e9e75233c8e3932e124b4ff302a1cea11617229)|
| Maxim Nosov | https://dev.to/mnosov622/working-in-multiple-branches-git-2kl9 | [issue-3](https://github.com/mnosov622/simple-ssg1/issues/3) , [issue-4](https://github.com/mnosov622/simple-ssg1/issues/4) | [merge_issue-4](https://github.com/mnosov622/simple-ssg1/commit/0deca1b8a6793a66ef01b763c03baa9090794e65) , [merge_issue-3](https://github.com/mnosov622/simple-ssg1/commit/15ceb062ddaa6da10361954230995328657c75fe) |
Mario Leonardo | https://dev.to/ririio/adding-more-functionalities-40b9 | [Issue-11](https://github.com/Ririio/ririio-ssg/issues/11), [Issue-12](https://github.com/Ririio/ririio-ssg/issues/12) | [Issue-11](https://github.com/Ririio/ririio-ssg/commit/1bd556356da5cc64230338be90c91ac89699aae6), [Issue-12](https://github.com/Ririio/ririio-ssg/commit/073be85ac59dce84b430892658d69ce42669cf04)
Chan Dinh (Oscar) Phu | https://dev.to/lostbutton/merging-on-github-24e9 | [issue-8](https://github.com/LostButton/my-button-ssg/issues/8), [issue-9](https://github.com/LostButton/my-button-ssg/issues/9) | [issue-8](https://github.com/LostButton/my-button-ssg/commit/fab6d0fb95d9c05cc8cf0cf9970a2e3122c43644), [issue-9](https://github.com/LostButton/my-button-ssg/commit/3f57f2761b78e2d80adbe57a36797e42d9318593)
| Rudy Chung | https://dev.to/rudychung/osd600-lab-3-1142 | [13](https://github.com/rudychung/SauSaGe/issues/13), [14](https://github.com/rudychung/SauSaGe/issues/14), | [b27e0b91](https://github.com/rudychung/SauSaGe/commit/b27e0b91274a422951fe592aa7574683b892aed2), [03d7c91b](https://github.com/rudychung/SauSaGe/commit/03d7c91b72453987ffd9539a8a4185078d5226f5) |
| Denes Adam Dolhay | https://dev.to/dadolhay/osd600-lab-3-4g2o | [issue-8](https://github.com/dadolhay/dadolhay-ssg/issues/8), [issue-9](https://github.com/dadolhay/dadolhay-ssg/issues/9) | [commit for issue 8](https://github.com/dadolhay/dadolhay-ssg/commit/33c3cf2c6e394d469bf9a212e6b842be6e539132), [commit for issue 9](https://github.com/dadolhay/dadolhay-ssg/commit/0588c500e50054d0e1f0e5d73d6822f53a1ad8b8) |
| Alexander Samaniego | https://dev.to/alexsam29/dps909-blog-lab-3-managing-simultaneous-changes-988 | [Issue 14](https://github.com/alexsam29/ssg-cli-tool/issues/14), [Issue 15](https://github.com/alexsam29/ssg-cli-tool/issues/15) | [Issue 14 Merge](https://github.com/alexsam29/ssg-cli-tool/commit/d49eaccf8216d3524985a469d1c142d470399097), [Issue 15 Merge](https://github.com/alexsam29/ssg-cli-tool/commit/1ba7058388d424a347709237ec4c51c77fb3a219)
| Chen-Yuan Chu | https://dev.to/cychu42/merging-branches-32m | [11](https://github.com/cychu42/staticSiteCon/issues/11), [12](https://github.com/cychu42/staticSiteCon/issues/12) | [f46ef48](https://github.com/cychu42/staticSiteCon/commit/f46ef487ade5707492ef6e7adbe13ec49c1b0325), [e97e208](https://github.com/cychu42/staticSiteCon/commit/e97e20898ec87231d7afaead04340cb9356ec5ad)
| Artem Tanyhin | [SSGo 0.3 and Notorious Git Merges](https://dev.to/devils2ndself/ssgo-03-and-notorious-git-merges-1e1o) | [10](https://github.com/devils2ndself/SSGo/issues/10), [11](https://github.com/devils2ndself/SSGo/issues/11) | [Fast-forward](https://github.com/devils2ndself/SSGo/commit/582ec83fc6fe91fa7904056e4a46ca47380e7877), [Recursive](https://github.com/devils2ndself/SSGo/commit/d6960f5ffa94796d39278955146d5caca3692cd4) |
| Neil An | [https://dev.to/neilan99/adding-features-to-my-ssg-with-multiple-branches-jma](https://dev.to/neilan99/adding-features-to-my-ssg-with-multiple-branches-jma) | [11](https://github.com/NeilAn99/nan1-ssg/issues/11), [12](https://github.com/NeilAn99/nan1-ssg/issues/12) | [f277bc4d](https://github.com/NeilAn99/nan1-ssg/commit/f277bc4df8886e43078876ec7900b49f9461c726), [88cd1340](https://github.com/NeilAn99/nan1-ssg/commit/88cd13409827c19be7b76ec851a5a19b3cb1a28c) |
| Gulnur Baimukhambetova  | https://dev.to/gulyapulya/my-first-merge-1hok | [8](https://github.com/gulyapulya/SSGulnur/issues/8), [9](https://github.com/gulyapulya/SSGulnur/issues/9) | [1d14563](https://github.com/gulyapulya/SSGulnur/commit/1d14563aae145d8b25dbd1e716ac4ef93571f255), [f966533](https://github.com/gulyapulya/SSGulnur/commit/f966533753cab49033655c78d1bb9b24b0a0fd0e)|
| Batuhan Ipci | https://dev.to/batunpc/palpatine-supports-markdown-minor-release-4cb8 |[9](https://github.com/batunpc/palpatine/issues/9),[10](https://github.com/batunpc/palpatine/issues/10)|[2296034](https://github.com/batunpc/palpatine/commit/2296034db7ad36bb5bfeaeb53508b54c045a79ca), [37d8c11](https://github.com/batunpc/palpatine/commit/37d8c1144e1c59bc9b79c9f5d9140e006e248a4f)|
| Samina Rahman Purba | https://dev.to/saminarp/my-experience-with-github-topic-branches-4cbg |[9](https://github.com/saminarp/rwar/issues/9),[10](https://github.com/saminarp/rwar/issues/10)|[7546901](https://github.com/saminarp/rwar/commit/7546901318aecfaa12dea0ec638f88e6d5285bb0), [9eae23b](https://github.com/saminarp/rwar/commit/9eae23b97d40f4e1efc72d54cb1f49a03753cceb)|
| Rohan Kaicker | https://dev.to/rokaicker/osd600-blog-5-lab-3-575n |[25](https://github.com/rokaicker/StaticSiteGenerator/issues/25),[26](https://github.com/rokaicker/StaticSiteGenerator/issues/26),[27](https://github.com/rokaicker/StaticSiteGenerator/issues/27),[28](https://github.com/rokaicker/StaticSiteGenerator/issues/28)|[bfb3b2c](https://github.com/rokaicker/StaticSiteGenerator/commit/bfb3b2cfe088e5f2284e51402e33b02f3b078bf1),[f4fb9a8](https://github.com/rokaicker/StaticSiteGenerator/commit/f4fb9a87f6f13ed12901ca7c07f45415f3991f9a),[c45f2c2](https://github.com/rokaicker/StaticSiteGenerator/commit/c45f2c21c18c54df893a0fc37257d1a14002704b),[272b410](https://github.com/rokaicker/StaticSiteGenerator/commit/272b410f6f5dd0fda5d0fd77a8be1944811aa2b4)|
| Stefan Frunza | https://dev.to/sfrunza13/working-in-parallel-50kh | [#6](https://github.com/sfrunza13/SiteGenerationTool/issues/6), [#7](https://github.com/sfrunza13/SiteGenerationTool/issues/7) | [4c9657a](https://github.com/sfrunza13/SiteGenerationTool/commit/4c9657a24ee9221e8083e8ba9c2dddb9f6541dee), [8302b5](https://github.com/sfrunza13/SiteGenerationTool/commit/8302b57f5160069da0be70014459367f893db177)
| Eakampreet Singh | https://dev.to/eakam/merging-parallel-branches-without-prs-in-github-k0k | [30](https://github.com/Eakam1007/rost_gen/issues/30), [31](https://github.com/Eakam1007/rost_gen/issues/31) | 30([eb28ba5](https://github.com/Eakam1007/rost_gen/commit/eb28ba577991c03e4f8ca053979ffc35f400af67), [107aae5](https://github.com/Eakam1007/rost_gen/commit/107aae547ede87605714870b51a6045e3e377d12)) 31([f701e10](https://github.com/Eakam1007/rost_gen/commit/f701e109cd3ecf7d34f8f05c78290cb5f266fa55)) |
| Anshul Gandhi | https://dev.to/anshul137/dps909-blog-static-site-generatorag-ssg-lab-3-4imb | [8](https://github.com/anshul137/ag-ssg/issues/8), [9](https://github.com/anshul137/ag-ssg/issues/9) | [67d31bc](https://github.com/anshul137/ag-ssg/commit/67d31bc6b8df56d22a4dfe012a8cd30ac8ab9cd4) , [26a647d](https://github.com/anshul137/ag-ssg/commit/26a647d2531c79f2947265f51ba20a043a35b7f8) |
| Taimoor Dawami | https://dev.to/tdaw/osd600-enhancing-siteits-markdown-features-41pd | [14](https://github.com/SerpentBytes/siteit/issues/14),[16](https://github.com/SerpentBytes/siteit/issues/16), [18](https://github.com/SerpentBytes/siteit/issues/18) | [ecb92](https://github.com/SerpentBytes/siteit/commit/ecb92bdef3ba6522caf95b773cb04cf3a6fe192f),[575aa](https://github.com/SerpentBytes/siteit/commit/575aadd7b2dcc04dbf7f2ddc402afa2dc3501f3b), [5e31d](https://github.com/SerpentBytes/siteit/commit/5e31d0bdbb958e9265bcecd8215d91bd89481fa7)
| Arryell Parris | https://dev.to/aparris21/lab-3-working-in-multiple-branches-444o | [issue-19](https://github.com/a-parris21/ap21-ssg/issues/19), [issue-20](https://github.com/a-parris21/ap21-ssg/issues/20), [issue-21](https://github.com/a-parris21/ap21-ssg/issues/21) | [issue-19 merge](https://github.com/a-parris21/ap21-ssg/commit/7517130), [issue-20 merge](https://github.com/a-parris21/ap21-ssg/commit/51d58d9) |
| Ivan Gabrovsky | https://www.blogger.com/blog/post/edit/preview/6071626644820447888/8150227004142188675 | [issue-5](https://github.com/IvaniGabrovsky/text-ssg-tool/issues/5), [issue-6](https://github.com/IvaniGabrovsky/text-ssg-tool/issues/6), | [pull request-7](https://github.com/IvaniGabrovsky/text-ssg-tool/pull/7), [pull request-8](https://github.com/IvaniGabrovsky/text-ssg-tool/pull/8) |
| Tymur Levtsun | https://dev.to/myrfion/permorming-merges-in-izyum-1p5c | [issue-13](https://github.com/Myrfion/izyum/issues/13), [issue-14](https://github.com/Myrfion/izyum/issues/14), | [issue-13 merge](https://github.com/Myrfion/izyum/commit/5ddf36f47e5a0873677e8f9de91d8d04400f8b227), [issue-14 merge](https://github.com/Myrfion/izyum/commit/52f68f49e48e4d3a14f1c8c7ea8a28fc5d350d15) |



