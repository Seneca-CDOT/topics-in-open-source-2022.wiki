# Lab 2

## Due Date

Friday Sept 23 by Midnight.

## Overview

This week we are going to practice contributing and submitting Pull Requests to other repos we don't own.  This lab will help you gain experience doing the following:

- forking and cloning other projects
- creating branches to work on new features and fix bugs
- working on code you didn't write, trying to maintain the original style and not break things 
- working with Markdown
- creating pull requests
- collaborating with other developers on GitHub
- reviewing code changes
- updating your pull requests to include fixes for review comments

## Step 1. Pick a Project

Pick another student's SSG project from the [Release 0.1 Submissions list](https://github.com/Seneca-CDOT/topics-in-open-source-2022/wiki/release-0.1#submission).  You can work on **any** project other than your own, and you do **not** need to work with the same partner each week.  Ideally, make sure no one else is working on this repo (one student per repo for this lab, please). 

## Step 2. Pick a Markdown Feature to Add

You are asked to add initial support for Markdown in your partner's static site generator.  [Markdown](https://en.wikipedia.org/wiki/Markdown) is a simple addition to plain text files that allows for document formatting and structure to be applied easily.  It is much simpler than HTML, but supports many of the same features.  This document was written in Markdown, which GitHub used to create the HTML you see in your browser.

You will make two changes to your partner's repo:

1. Modify the file handling so that it supports both `.txt` files as well as `.md` (i.e., Markdown files).  If the file extension is `.txt`, process the file exactly the same way it is done now (i.e., no changes).  However, if the file extension is `.md`, add some extra processing (a new function, another class, a new module, etc. as makes sense) to parse one aspect of Markdown into HTML.
2. Choose at least **one** of the Markdown syntax features for [Italics, Bold, Heading 1, Heading 2, or a Link](https://commonmark.org/help/) and implement it.

NOTE: please hand-code your Markdown support vs. adding an existing open source Markdown parser, library, or framework.  You can switch to a full markdown-parser in later weeks.  Initially, I want you to try implementing this manually.

## Step 3. File an Issue

Search through the existing Issues to make sure no one has filed an Issue for Markdown support yet.  If there is one already, move on to another project repo.

If there isn't, file an **Issue** to add Markdown support.  Describe what you want to do, and mention that you'd like to work on this.  Give enough information for the project owner to understand what you plan on doing, and give feedback about how they want it done.

## Step 4. Fork, Clone, Branch

**Fork** the other student's project on GitHub, then **clone** your fork.  Next, create a branch for your work.  If you filed Issue #5, name your new branch `issue-5`:

```sh
git checkout -b issue-5
```

Do all of your changes (i.e., all of your commits) on this branch, **not** the `main` branch.

## Step 5. Write the Code

First, read the existing code.  Get a sense of how it's organized (files, classes, functions), and make sure you can run it. If the code is broken before you begin making changes, it will be hard to test your work.  If you're unclear about how something is written, ask the owner for tips.  Remember, open source is a team sport.  You don't need to struggle on your own in silence.  Use the community to discuss your work and get help.

Once you understand the existing code, start making changes to the existing code in order to implement your Markdown support.  Make sure you write your code as closely to the style of the original author as possible.  Make it look like the same person wrote all the code.  Pay attention to how they name things, how they do formatting, where they put things, etc.

Try to change as little as possible in the existing code.  Don't start rewriting everything because you like a different style.  Don't touch code that is unrelated to your changes.  Don't fix bugs unrelated to your current work (that should be done in another issue, pull request, branch). Be focused! Touch only the code you need to in order to make your changes work.  Write as little code as possible, while still making sure the feature works.  NOTE: if you do find other bugs while you are working, feel free to file additional issues in the other student's repo.

As you work, **commit** changes to your branch.  For example, you might start by adding support for `.md` files along with `.txt`.  Once that's written, you should commit your code before proceeding further.  Your commits should be small, and tell a story: "Get the first part working", "Get the second part working", etc.

Make sure your changes don't break the original code.  Test, test, test, and test again.  When you are satisfied that things are working, proceed to step 6.

## Step 6. Update the Docs or Other files

Because your code is adding a feature, it's likely that you need to update other non-code files as well.  For example, the docs (README) will need to be updated with info about Markdown, as well as discussing how to use the particular bits of Markdown you added.  There could be other files that need to be updated as well.

Making changes to a project often involves updating code, tests, dependencies, etc.  Make sure you look for all the places you need to update things.  Include all of these related changes in your branch.

## Step 7. Create a Pull Request

When you're finished Steps 1-6, create a **Pull Request**.  Start by pushing your branch to your fork on GitHub (i.e. your `origin`).  Assuming you were working on a branch called `issue-5`:

```sh
git push origin issue-5
```

Obviously you should rename `issue-5` to the actual branch name you are using.

Follow [these steps](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to create a Pull Request from your branch.  Pay attention to the following:

1. Pick the correct branch in your repo (e.g., `issue-5` for you and `master` or `main` for the original repo).  You want your work to get merged into the original project's `master` or `main` branch eventually
1. Write a complete **title** for your pull request.  For example, "Add initial support for Markdown"
1. Write a complete **description** of what you did, including info that this `Fixes #5` (or whatever Issue number you are fixing). [GitHub will automatically link an Issue and Pull Request for you if you use the correct syntax](https://docs.github.com/en/free-pro-team@latest/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword).  In your description, talk about what you changed in the code, how you did it, explain why you made certain choices, and discuss any problems you encountered or bugs you know about.  Make sure the project owner can understand why and what you want to change with your pull request.  Be detailed!

## Step 8. Get Feedback and Update your Pull Request

Find the original repo's owner on Slack, and politely ask them to review your Pull Request.  It is almost guaranteed that they will ask you to make changes (NOTE: if you are reviewing someone else's changes to your repo, please ask them to change something so they can practice this part, even if it's small).

When you are asked to make changes, go back to your code and make sure you are on the same branch that you submitted.  For example, `git checkout issue-5` to get on the `issue-5` branch.

Edit the code to address the reviewer's comments.  Make sure you deal with all of them!  When you're done, add another commit to this branch:

```sh
git checkout issue-5
git add file1
git commit -m "Updating x, y, and z based on review feedback"
git push origin issue-5
```

Again, change `issue-5` to whatever branch you are working on.  Once you've done this, go back to the Pull Request on GitHub and leave a comment telling the reviewer you have completed all their changes, and what you did to accomplish them.

Repeat this cycle as many times as necessary for the [project owner to Approve your changes](https://docs.github.com/en/enterprise/2.13/user/articles/approving-a-pull-request-with-required-reviews) and [merge your work](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request). 

NOTE: if you are merging another student's work on your `master`/`main` branch, make sure you pull these changes into your local machine afterward (assuming you are working on the `main` branch):

```sh
git checkout main
git pull origin main
```

This will bring all of the new code changes into the repo on your local machine so that you can build on top of them.  If you forget to do this, the changes will be included in your repo on GitHub but **not** in your locally cloned repo.

Also, make sure the original Issue gets closed once the Pull Request is merged.  It might have happened automatically, depending on whether or not the original issue included the text `Fixes #5` (or whatever the issue number is) in the description.

## Step 9. Write a Blog Post

Write a blog post about the process of contributing a code change to another project.  In your post, include links to everything you discuss (e.g., the project repo, your issue, your pull request). Discuss what you did, the changes you made for your feature, and the process of getting your work accepted.  What problems did you have?  What did you learn?  What would you do differently next time?

If your repo received a pull request, please also talk about what it was like to get a submission.  How much did you need the author to change?  How did that process go?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)            | Your PR (URL) | PR(s) to Your Repo, if any (URL) |
|---------------|----------------------------|---------------|----------------------------------|
| Example Name   | [Post Name](https://example.com/blog/1) | [Tool Name, PR6](https://github.com/example/tool-name/pulls/6) | [Tool Name, PR8](https://github.com/example2/another-tool-name/pulls/8) |
| Denes Adam Dolhay | [Lab2](https://dev.to/dadolhay/osd600-lab2-3583) | [ririio-ssg Pull10](https://github.com/Ririio/ririio-ssg/pull/10) | [dadolhay-ssg Pull7](https://github.com/dadolhay/dadolhay-ssg/pull/7) |
| Tong Liu   | [Reflect on Lab 2.](https://dev.to/liutng/reflect-on-lab-2-pdd) | [pdrozd-ssg, PR7](https://github.com/P-DR0ZD/pdrozd-ssg/pull/7) | [SSGifier, PR6](https://github.com/liutng/SSGifier/pull/6) |
| Artem Tanyhin | [Contributing is fun!](https://dev.to/devils2ndself/contributing-is-fun-31k1) | [rudychung, PR10](https://github.com/rudychung/SauSaGe/pull/10) | [devils2ndself, PR9](https://github.com/devils2ndself/SSGo/pull/9) |
| Wonkeun No | [Also First Time I Work on Someone's Code](https://dev.to/genne23v/also-first-time-i-work-on-someones-code-f6m) | https://github.com/rokaicker/StaticSiteGenerator/pull/12 | |
| Mario Leonardo | [Thoughts on working on some else's code](https://dev.to/ririio/thoughts-on-working-on-some-elses-code-mja) | [dadolhay-ssg, PR07](https://github.com/dadolhay/dadolhay-ssg/pull/7) | [ririio-ssg, PR10](https://github.com/Ririio/ririio-ssg/pull/10) |
| Rudy Chung | [OSD600 Lab 2](https://dev.to/rudychung/osd600-lab-2-1al2) | [SiteGenerationTool, PR5](https://github.com/sfrunza13/SiteGenerationTool/pull/5) | [SauSaGe, PR9](https://github.com/rudychung/SauSaGe/pull/9), [SauSaGe, PR10](https://github.com/rudychung/SauSaGe/pull/10) |
| Chan Dinh (Oscar) Phu | [First Pull Request](https://dev.to/lostbutton/first-pull-request-pn) | [rost_gen, PR26](https://github.com/Eakam1007/rost_gen/pull/26) | [my-button-ssg, PR7](https://github.com/LostButton/my-button-ssg/pull/7) |
| Maxim Nosov | [Contribution to project](https://dev.to/mnosov622/contribution-to-project-26oo) | [pull request](https://github.com/LostButton/my-button-ssg/pull/7) |
| Neil An | [Contributing to another SSG project](https://dev.to/neilan99/contributing-to-another-ssg-project-5fif) | [StaticSiteGenerator, PR9](https://github.com/rokaicker/StaticSiteGenerator/pull/9) | [nan1-ssg, PR7](https://github.com/NeilAn99/nan1-ssg/pull/7)
| Rohan Kaicker | [OSD600 Blog #4 - Lab 2](https://dev.to/rokaicker/osd600-blog-4-lab-2-1302) | [nan1-ssg, PR7](https://github.com/NeilAn99/nan1-ssg/pull/7) | [rohan-ssg, PR9](https://github.com/rokaicker/StaticSiteGenerator/pull/9), [rohan-ssg, PR12](https://github.com/rokaicker/StaticSiteGenerator/pull/12)
| Piotr Drozd | [Lab 2 Blog](https://dev.to/pdr0zd/open-source-lab-2-4i2h) | [My Pull Request](https://github.com/liutng/SSGifier/pull/9) | [Tong's Request](https://github.com/P-DR0ZD/pdrozd-ssg/pull/9)
| Batuhan Ipci | [palpatine received its first PR](https://dev.to/batunpc/palpatine-received-its-first-pull-request-532a) | [rwar, PR#8](https://github.com/saminarp/rwar/pull/8) | [palpatine,  PR#7](https://github.com/batunpc/palpatine/pull/7)
| Alexander Samaniego | [Lab 2: Contributing and Submitting Pull Requests](https://dev.to/alexsam29/dps909-blog-lab-2-contributing-and-submitting-pull-requests-355o) | [staticSiteCon, PR#8](https://github.com/cychu42/staticSiteCon/pull/8) & [staticSiteCon, PR#10](https://github.com/cychu42/staticSiteCon/pull/10) | [ssg-cli-tool, PR#10](https://github.com/alexsam29/ssg-cli-tool/pull/10)
| Stefan Frunza | [Request 2 Pull](https://dev.to/sfrunza13/request-2-pull-oma) | [SauSaGe, issue 7 #9](https://github.com/rudychung/SauSaGe/pull/9) [Update README.md #12](https://github.com/rudychung/SauSaGe/pull/12) | [SiteGenerationTool Markdown support #5](https://github.com/sfrunza13/SiteGenerationTool/pull/5) 
| Chen-Yuan Chu | [Experience of Project Contribution](https://dev.to/cychu42/experience-of-project-contribution-an9) | [ssg-cli-tool, PR10](https://github.com/alexsam29/ssg-cli-tool/pull/10) | [staticSiteCon, PR8](https://github.com/cychu42/staticSiteCon/pull/8) [staticSiteCon, PR10](https://github.com/cychu42/staticSiteCon/pull/10) 
| Samina Rahman Purba | [My First GitHub Pull Request](https://dev.to/saminarp/my-first-github-pull-request-3dbe) | [palpatine, PR7](https://github.com/batunpc/palpatine/pull/7) | [rwar, PR8](https://github.com/saminarp/rwar/pull/8)
| Anshul Gandhi | [Lab2 Pull Request ](https://dev.to/anshul137/dsp909-topics-in-open-source-lab2-56p7) | [ap21-ssg, PR8](https://github.com/a-parris21/ap21-ssg/pull/8)| [ag-ssg, PR7](https://github.com/anshul137/ag-ssg/pull/7) |
| Arryell Parris | [First GitHub pull req + Lab2](https://dev.to/aparris21/first-github-pull-req-lab2-1kp9) | [ag-ssg, PR7](https://github.com/anshul137/ag-ssg/pull/7) | [ap21-ssg, PR8](https://github.com/a-parris21/ap21-ssg/pull/8) |
| Eakampreet Singh | [Contributing to another ssg project](https://dev.to/eakam/contributing-to-another-ssg-project-22g2) | [SSGo, PR9](https://github.com/devils2ndself/SSGo/pull/9) | [rost_gen, PR26](https://github.com/Eakam1007/rost_gen/pull/26) |
| Tymur Levtsun | [A short story about my first time contributing to somebody's repo](https://dev.to/myrfion/a-short-story-about-my-first-time-contributing-to-somebodys-repo-eh5) | [Siteit](https://github.com/SerpentBytes/siteit/pull/13) | [izyum](https://github.com/Myrfion/izyum/pull/10) |
| Taimoor Dawami | [Working On My First Pull Request](https://dev.to/tdaw/working-on-my-first-pull-request-338f)| [Izyum, PR10](https://github.com/Myrfion/izyum/pull/10) | [Siteit, PR13](https://github.com/SerpentBytes/siteit/pull/13)
| Gulnur Baimukhambetova | [My first pull request!](https://dev.to/gulyapulya/my-first-pull-request-1dec)| [rohan-ssg, PR24](https://github.com/rokaicker/StaticSiteGenerator/pull/24) | [SSGulnur, PR7](https://github.com/gulyapulya/SSGulnur/pull/7)
| Ivan Gabrovsky | [Pull request for lab 2!](https://blogforwebdevelopment.blogspot.com/2022/09/lab-2-blog.html)| [rohan-ssg, PR24](https://github.com/alexsam29/ssg-cli-tool/issues/11) | [SSGulnur, PR7](https://github.com/alexsam29/ssg-cli-tool/issues/12)