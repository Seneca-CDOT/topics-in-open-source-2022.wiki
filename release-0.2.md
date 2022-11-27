# Release 0.2

## Due Date

Monday October 31 by Midnight, with **weekly** blog posts and updates to the wiki below throughout October

## Overview

This second release is meant to get you contributing to real open source projects, furthering your git, GitHub, and open source experience.

For the month of October, we will be participating in [Hacktoberfest](https://hacktoberfest.com/), a yearly event to encourage new people to get involved in the open source community.

I have created a [video to discuss Hacktoberfest and this release in more detail](https://www.youtube.com/watch?v=HvRUFzIT2jY), which you are encouraged to watch before you begin.

You can also read my blog posts about Seneca open source students doing Hacktoberfest in the past:
- [2018 Summary](https://blog.humphd.org/observations-on-hacktoberfest-2018/)
- [2019 Summary](https://blog.humphd.org/hacktoberfest-2019/)

## Learning Goals

The goal of this second release is to help you gain experience and confidence in contributing to open source projects through direct involvement in a number of real projects.  As a result, you will learn more about what it's like to work within the open source development community.  Finally, you will participate in a global event, and get a chance to network in the industry.

This release will also help you to continue to develop your blogging skills, and practice software planning, estimating, and scheduling, as you work to complete your pull requests each week.

## Hacktoberfest

Start by registering with your GitHub info on the [Hacktoberfest web page](https://hacktoberfest.com/).  You might also want to join the [Hacktoberfest Discord server](https://discord.gg/hacktoberfest), in order to get help or find interesting projects.

You are then asked to **complete 4 pull requests** during October, doing roughly **1 pull request per week**.  All 4 PRs must be completed by Monday Oct 31, and you are asked to work on **3 separate repos/projects** (i.e., you can't do all 4 PRs in one project).  You will also be required to **blog each week about your progress** (see below).  The complete list of rules for Hacktoberfest are [here](https://hacktoberfest.com/participation).

You are expected to make **steady progress** through your 4 pull requests.  That is, each one should build on the previous one in some way.  You can't, for example, fix 4 spelling mistakes in a single project.  Rather, use each pull request as an opportunity to try something new, and to push yourself a little bit further.  Your 4th PR should be more complex and larger than your first.

You shouldn't take on huge issues in projects you don't understand and overwhelm yourself.  But you should challenge yourself to work just a bit outside your current skill and comfort zones.  The goal is to progress in your experience, competence, and confidence.

NOTE: many people "cheat" at Hacktoberfest by creating repositories that are simply lists of words, movie titles, algorithms, etc and aren't really open source projects.  Please refrain from contributing to these repos.  Make sure you are picking issues from existing, real open source projects.  If you're not sure, ask your professor.

### Picking Open Source Projects

You can work on any GitHub hosted open source project, but be aware of the following:

1. You may not work on a student project, or a project for another class (e.g., I will not count PRs to the link checking repos from 0.1)
1. Look for repos with the [Hacktoberfest topic](https://github.com/topics/hacktoberfest) and/or [Issues with the Hacktoberfest label](https://github.com/search?q=label%3Ahacktoberfest&state=open&type=Issues). If you want to work on a repo/issue that doesn't have the "Hacktoberfest" topic or label, ask the maintainers of the project if they can add it for your PR.
1. Look at the projects that previous Seneca students worked on during Hacktoberfest in [2018](https://github.com/humphd/hacktoberfest-at-seneca-2018/wiki/Student-Submissions), [2019](https://wiki.cdot.senecacollege.ca/wiki/OSD_%26_DPS909_Fall_2019_-_Release_0.2#Submission), and [2020](https://github.com/Seneca-CDOT/topics-in-open-source-2020/wiki/release-0.2#submission).
1. You should avoid "Hacktoberfest" specific repos, which are created simply to allow people to create silly PRs (i.e., "add your name to this list!").  Pick real open source projects.
1. You should avoid projects that are abandoned or no longer actively maintained.  Pick active projects, where you can get your work merged.
1. You need to work on 3 different GitHub repos during the month.
 
If you are unsure whether a repo or project is acceptable, ask your professor.

### Finding Issues to Work on

Finding good issues takes time (often a lot of time), so be patient and leave yourself plenty of time.  Also be aware that there will be thousands of other people contributing to Hacktoberfest, and competing with you for issues.

Here are some links to queries and tools for finding potential issues to work on:

* [Awesome For Beginners](https://github.com/MunGell/awesome-for-beginners) - a list of open source projects in various languages that are known to be welcoming to new developers
* [Issues labelled 'Hacktoberfest'](https://github.com/search?l=&o=desc&q=label%3Ahacktoberfest+state%3Aopen&s=updated&type=Issues) - be aware that there will likely be a lot of competition for these
* [Issues labelled 'good first issue'](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+sort%3Acomments-asc+is%3Apublic+label%3A%22good+first+issue%22) - sorted by least commented.  Try different ways of sorting them, for example [by newest](https://github.com/issues?page=2&q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22+sort%3Acreated-desc)
* [Up For Grabs](https://up-for-grabs.net/#/) - curated list of projects with beginner-friendly issues
* [Finding Open Source Projects on GitHub](https://help.github.com/en/articles/finding-open-source-projects-on-github) - an article on different ways to search for projects on GitHub

Some other tips when searching for issues on GitHub:

* You can specify the `user` field, if you want to limit your search to an organization or company, for example [user:microsoft](https://github.com/search?q=is%3Aopen+is%3Aissue+user%3AMicrosoft+label%3A"good+first+issue"&type=Issues) would show only issues belonging to Microsoft repos.
* You can limit to a particular programming language using the `language` field, `language:python`.

### Fixing Your Issues

I have created two videos to walk you through the process of contributing to open source projects on GitHub:
- [Adding a feature to a small project](https://www.youtube.com/watch?v=s28g7yfU-vo)
- [Fixing a bug in a large project](https://www.youtube.com/watch?v=mNuHA7vH6Wc)

When you find an issue that you want to work on, you are encouraged to **leave a comment** telling the project maintainers.  This will help signal to other developers that you are working on it, and (hopefully) not submit a fix.  Some people don't follow this rule, and submit fixes anyway.  If this happens to you, talk to your professor.

Submit a pull request for your fix, following all guidelines for the project (see their `README.md` and `CONTRIBUTING.md` docs).  Make sure your pull request is high quality, doesn't touch lines/files that aren't related to your fix, and has proper indenting and code formatting.  Pay attention to small things.

**You are expected to make any fixes that your reviewers request** in subsequent commits.  Be professional in your communication and the code you submit.  Submitting a pull request, but then abandoning it when you get feedback is not acceptable.

### Getting Help

At every stage of your work, make sure you ask for help, and get feedback from others in the community by asking questions.  Don't struggle on your own and get stuck, or miss the due date.

Please use Slack to help with communication.  If you can't get a maintainer for a repository to respond to your Issues, or give feedback on reviews, you should try and reach out on Slack.  If that doesn't work, consider switching to contribute to another repository.

### Weekly Blogging

Each week during October you will be asked to **blog** about your progress.  These blogs will help you stay on track, and spread your work out during the month.  **You cannot possibly do this assignment the week or night before it is due, so manage your time well.**

Your blog posts should include things like:

* Which issue did your work on? Always include links to URLs so readers can find them.
* What was the issue about?
* What did you need to do to prepare the fix?  Was there much setup?
* What did you need to learn in order to make the fix?
* Explain the code for your fix.  How does it work?
* If possible, include some kind of demo of the code before/after the fix (not all issues will lend themselves to this, but if you can, consider using screenshots, etc).
* What research did you do?  Were there aspects of the issue that you found difficult?
* Did you have any interesting interactions with the project maintainers?
* What did you find difficult?  How did you overcome this?
* Link to your Pull Request

## Requirements

You will be graded on the following.  Please make sure you have addressed everything that makes sense below:

* Four (4) approved Pull Requests completed on time (i.e., not all in the final week) and including at least 3 different project repos.
* Clear progression in your work (i.e., you did more than fix 4 spelling mistakes)
* Professional and respectful interactions in your issue with maintainers, good communication in issues and pull requests.
* Pull Requests should reference the Issue Number in its description (e.g., "Fixes #7: Add feature to do ..."), and include sufficient information about changes you made
* All work is done on a new branch (e.g., if you are fixing Issue 123, use `issue-123` as your branch name)
* Proper code to fix your Issues
* Code follows style of the original repository author(s)
* All review comments have been addressed, and subsequent commits have been added to correct any problems.  Ideally your Pull Request is merged.
* Weekly Blog Posts
    * Discussion of the changes you made.  What was your process?  What did you learn?  What would you do differently next time, or what worked and you would do again?
    * Link to the Issues you filed, and discuss the bug/problem/addition you wanted to address.
    * Link to the Pull Requests you created, and discuss the fix.
    * Discussion of what you did to address your review comments.
* Final recap blog post about everything you did in October, how you've progressed, and what you learned.

## Submission

Please add a section for yourself to this document, copy/pasting the template below.  Each week you should update your data for blogs, pull requests and issues you are working on:

***

#### [GitHubUserName](https://github.com/GitHubUserName) - Student Name

##### Issues

* https://github.com/example/issues/1
* https://github.com/example2/issues/2
* https://github.com/example3/issues/3
* https://github.com/example4/issues/4

##### Pull Requests

1. https://github.com/example/pull/1
1. https://github.com/example2/pull/2
1. https://github.com/example3/pull/3
1. https://github.com/example4/pull/4

##### Blog Posts

1. https://student.blog.com/hacktoberfest-week-one
1. https://student.blog.com/hacktoberfest-week-two
1. https://student.blog.com/hacktoberfest-week-three
1. https://student.blog.com/hacktoberfest-week-four
1. https://student.blog.com/hacktoberfest-recap

***

#### [gulyapulya](https://github.com/gulyapulya) - Gulnur Baimukhambetova

##### Issues

* https://github.com/tonybaloney/vscode-pets/issues/185
* https://github.com/intel/cve-bin-tool/issues/1985
* https://github.com/FreshRSS/FreshRSS/issues/4661
* https://github.com/pandas-dev/pandas/issues/48855

##### Pull Requests

1. https://github.com/tonybaloney/vscode-pets/pull/197
2. https://github.com/intel/cve-bin-tool/pull/2013
3. https://github.com/FreshRSS/FreshRSS/pull/4719
4. https://github.com/pandas-dev/pandas/pull/49064

##### Blog Posts

1. https://dev.to/gulyapulya/my-first-hacktoberfest-14l8
2. https://dev.to/gulyapulya/my-first-contribution-to-intel-n76
3. https://dev.to/gulyapulya/my-first-contribution-as-a-trilingual-3bnf
4. https://dev.to/gulyapulya/my-first-contribution-to-pandas-9ff
5. https://dev.to/gulyapulya/hacktoberfest-experience-wrap-up-and-tips-1pm5

***

[mnosov622](https://github.com/mnosov622) - Maxim Nosov

### Issues

1. https://github.com/Seneca-CDOT/telescope/issues/3445

2. https://github.com/kartik3805/QuickWiKi/issues/25

3. https://github.com/ashavijit/Meetify/issues/41

4. https://github.com/jsvigneshkanna/tailwind_ui_components/issues/190

### Pull Requests 

1. https://github.com/Seneca-CDOT/telescope/pull/3674

2. https://github.com/kartik3805/QuickWiKi/pull/31

3. https://github.com/ashavijit/Meetify/pull/44

4. https://github.com/jsvigneshkanna/tailwind_ui_components/pull/197

### Blog Posts

1. https://dev.to/mnosov622/first-contribution-to-a-project-3heh

2. https://dev.to/mnosov622/hacktoberfest-pr2-1j3a

3. https://dev.to/mnosov622/hacktoberfest-pr3-c99

4. https://dev.to/mnosov622/hacktoberfest-pr4-2l60

5. https://dev.to/mnosov622/hacktoberfest-summary-2nmb

***

[alexsam29](https://github.com/alexsam29) - Alexander Samaniego

### Issues

1. https://github.com/AndrGab/medirepoWeb/issues/33

2. https://github.com/Google-Developer-Student-Club-RJIT/remotebirdjobs-frontend/issues/34

3. https://github.com/Google-Developer-Student-Club-RJIT/remotebirdjobs-frontend/issues/19

4. https://github.com/arpitghura/typing-test/issues/44

### Pull Requests 

1. https://github.com/AndrGab/medirepoWeb/pull/38

2. https://github.com/Google-Developer-Student-Club-RJIT/remotebirdjobs-frontend/pull/37

3. https://github.com/Google-Developer-Student-Club-RJIT/remotebirdjobs-frontend/pull/48

4. https://github.com/arpitghura/typing-test/pull/48


### Blog Posts

1. https://dev.to/alexsam29/hacktoberfest-week-1-first-pull-request-31ie

2. https://dev.to/alexsam29/hacktoberfest-week-2-first-bug-fix-5ao3

3. https://dev.to/alexsam29/hacktoberfest-week-3-enhancing-a-feature-3iin

4. https://dev.to/alexsam29/hacktoberfest-week-4-finding-and-creating-issues-j79

5. https://dev.to/alexsam29/hacktoberfest-recap-bj6

***

#### [cychu42](https://github.com/cychu42) - Chen-Yuan Chu

##### Issues

* https://github.com/Seneca-CDOT/telescope/issues/3686
* https://github.com/mgreiler/se-unlocked/issues/131
* https://github.com/makoteq/metaxa/issues/17
* https://github.com/Seneca-CDOT/telescope/issues/3611

##### Pull Requests

1. https://github.com/Seneca-CDOT/telescope/pull/3698
1. https://github.com/mgreiler/se-unlocked/pull/159
1. https://github.com/makoteq/metaxa/pull/25
1. https://github.com/Seneca-CDOT/telescope/pull/3743

##### Blog Posts

1. https://dev.to/cychu42/hacktoberfest-week-1-document-translation-18hh
1. https://dev.to/cychu42/hacktoberfest-week-2-transcript-4f74
1. https://dev.to/cychu42/hacktoberfest-week-3-3im0
1. https://dev.to/cychu42/hacktoberfest-week-4-wrap-up-and-overflow-50fk
1. https://dev.to/cychu42/hacktoberfest-recap-5f5b

***


#### [anshul137](https://github.com/anshul137) - Anshul Gandhi

##### Issues

* https://github.com/Aatmaj-Zephyr/Basic-memory-game/issues/2
* https://github.com/Diptenusarkar/html.org.in/issues/17
* https://github.com/TheRedstoneRadiant/Qurl.gq/issues/24
* https://github.com/gita/bg-frontend/issues/104

##### Pull Requests

1. https://github.com/Aatmaj-Zephyr/Basic-memory-game/pull/80
2. https://github.com/Diptenusarkar/html.org.in/pull/30
3. https://github.com/TheRedstoneRadiant/Qurl.gq/pull/30
4. https://github.com/gita/bg-frontend/pull/113

##### Blog Posts

1. https://dev.to/anshul137/dps909-blog-first-contirbution-in-hacktoberfest-2d6k
2. https://dev.to/anshul137/dps909-blog-second-contirbution-in-hacktoberfest-334g
3. https://dev.to/anshul137/dps909-blog-third-contirbution-in-hacktoberfest-2585
4. https://dev.to/anshul137/dps909-blog-fourth-contirbution-in-hacktoberfest-343k
5. https://dev.to/anshul137/dps909-blog-final-blog-4b44

***

#### [devils2ndself](https://github.com/devils2ndself) - Artem Tanyhin

##### Issues

1. https://github.com/Seneca-CDOT/telescope/issues/3699
1. https://github.com/intel/cve-bin-tool/issues/2168
1. https://github.com/provectus/kafka-ui/issues/2721
1. https://github.com/GingerKiwi/alice-game/issues/5

##### Pull Requests

1. https://github.com/Seneca-CDOT/telescope/pull/3701
1. https://github.com/intel/cve-bin-tool/pull/2171
1. https://github.com/provectus/kafka-ui/pull/2804
1. https://github.com/GingerKiwi/alice-game/pull/8

##### Blog Posts

1. https://dev.to/devils2ndself/language-is-key-for-supporting-the-nation-3j7h
1. https://dev.to/devils2ndself/hacktoberfest-pr2-windows-isnt-the-greatest-os-for-development-4f41
1. https://dev.to/devils2ndself/hacktoberfest-pr3-monorepos-are-cool-but-come-at-a-cost-n9j
1. https://dev.to/devils2ndself/hacktoberfest-pr4-back-to-the-roots-34nh
1. https://dev.to/devils2ndself/hacktoberfestend-2mkk

***
#### [liutng](https://github.com/liutng) - Tong Liu

##### Issues

* https://github.com/EbookFoundation/free-programming-books/issues/7495
* https://github.com/CatimaLoyalty/Android/issues/1084
* https://github.com/CatimaLoyalty/Android/issues/1092
* https://github.com/AntennaPod/AntennaPod/issues/6167

##### Pull Requests

1. https://github.com/EbookFoundation/free-programming-books/pull/7494
2. https://github.com/CatimaLoyalty/Android/pull/1085
3. https://github.com/CatimaLoyalty/Android/pull/1095
4. https://github.com/AntennaPod/AntennaPod/pull/6168

##### Blog Posts

1. https://dev.to/liutng/hi-there-hacktober-3lcc
2. https://dev.to/liutng/reflect-on-pull-request-2-30na
3. https://dev.to/liutng/reflect-for-pull-request-3-1497
4. https://dev.to/liutng/reflect-for-pr-4-5do0
5. https://dev.to/liutng/a-very-late-coming-reflect-for-hacktober-2022-event-4680

***

#### [dadolhay](https://github.com/dadolhay) - Denes Adam Dolhay

##### Issues

1. https://github.com/openfoodfacts/hunger-games/issues/246
1. https://github.com/meilisearch/gatsby-plugin-meilisearch/issues/159
1. https://github.com/openinf/util-text/issues/56
1. https://github.com/openinf/util-text/issues/31

##### Pull Requests

1. https://github.com/openfoodfacts/hunger-games/pull/258
1. https://github.com/meilisearch/gatsby-plugin-meilisearch/pull/179
1. https://github.com/openinf/util-text/pull/117
1. https://github.com/openinf/util-text/pull/124

##### Blog Posts

1. https://dev.to/dadolhay/osd600-release-02-14-159b
1. https://dev.to/dadolhay/osd600-release-02-24-hnp
1. https://dev.to/dadolhay/osd600-release-02-34-318n
1. https://dev.to/dadolhay/osd600-release-02-44-40g3
1. https://dev.to/dadolhay/osd600-release-02-recap-55nl

***

#### [IvaniGabrovsky](https://github.com/IvaniGabrovsky) - Ivan Gabrovsky

##### Issues

* https://github.com/Seneca-CDOT/telescope/issues/3697
* https://github.com/oscarmorrison/md-page/issues/60
* https://github.com/Seneca-CDOT/telescope/issues/3734
* https://github.com/BrandonArmand/Binari/issues/69

##### Pull Requests

* https://github.com/Seneca-CDOT/telescope/pull/3700
* https://github.com/oscarmorrison/md-page/pull/61
* https://github.com/Seneca-CDOT/telescope/pull/3735
* https://github.com/BrandonArmand/Binari/pull/75

##### Blog Posts

* https://blogforwebdevelopment.blogspot.com/2022/10/octoberfest-week-1-blog.html
* https://blogforwebdevelopment.blogspot.com/2022/10/octoberfest-week-2-bog.html
* https://blogforwebdevelopment.blogspot.com/2022/10/octoberfest-week-3-blog.html
* https://blogforwebdevelopment.blogspot.com/2022/10/octoberfest-week-3-blog_29.html
* Week 4 blog has the same name as week 3 with the number 29 added to it. Just to make this clear.

***

#### [rokaicker](https://github.com/rokaicker) - Rohan Kaicker

##### Issues

* https://github.com/whyboris/Video-Hub-App/issues/726
* https://github.com/adonisjs/docs.adonisjs.com/issues/180 & https://github.com/adonisjs/docs.adonisjs.com/issues/147
* https://github.com/tinyhttp/tinyhttp/issues/360
* https://github.com/naveennamani/offline-docs/issues/2 

##### Pull Requests

1. https://github.com/whyboris/Video-Hub-App/pull/772
2. https://github.com/adonisjs/docs.adonisjs.com/pull/189 & https://github.com/adonisjs/docs.adonisjs.com/pull/191
3. https://github.com/tinyhttp/tinyhttp/pull/363
4. https://github.com/naveennamani/offline-docs/pull/14

##### Blog Posts

1. https://dev.to/rokaicker/first-time-contributing-to-a-public-repo-hacktoberfest-week-1-3nee
2. https://dev.to/rokaicker/hacktoberfest-week-2-pt-1-me1
3. https://dev.to/rokaicker/hacktoberfest-week-2-pt-2-273i
4. https://dev.to/rokaicker/final-hacktoberfest-pr-b5f
5. https://dev.to/rokaicker/hacktoberfest-conclusion-4bko

***

#### [batunpc](https://github.com/batunpc) - Batuhan Ipci

##### Issues

* https://github.com/tonybaloney/vscode-pets/issues/184
* https://github.com/intel/cve-bin-tool/issues/2120
* https://github.com/pavelkeyzik/pr-approve-generator/issues/2
* https://github.com/pavelkeyzik/pr-approve-generator/issues/7

##### Pull Requests

1. https://github.com/tonybaloney/vscode-pets/pull/199
2. https://github.com/intel/cve-bin-tool/pull/2122
3. https://github.com/pavelkeyzik/pr-approve-generator/pull/5
4. https://github.com/pavelkeyzik/pr-approve-generator/pull/8

##### Blog Posts

1. https://dev.to/batunpc/may-the-merge-be-with-you-hacktoberfest-1ok2
2. https://dev.to/batunpc/unit-testing-like-a-hacker-1e3m
3. https://dev.to/batunpc/easter-eggs-in-hacktoberfest-11ei

***


#### [saminarp](https://github.com/saminarp) - Samina Rahman Purba

##### Issues

* https://github.com/intel/cve-bin-tool/issues/2118
* https://github.com/intel/cve-bin-tool/issues/2118
* https://github.com/ifmeorg/ifme/issues/2128
* https://github.com/esatya/rahat-agency/issues/235

##### Pull Requests

1. https://github.com/intel/cve-bin-tool/pull/2123
2. https://github.com/intel/cve-bin-tool/pull/2123
3. https://github.com/ifmeorg/ifme/pull/2181
4. https://github.com/esatya/rahat-agency/pull/234

##### Blog Posts

1. https://dev.to/saminarp/things-i-learned-through-my-first-hacktoberfest-pull-requests-4na1
2. https://dev.to/saminarp/on-persistence-collaboration-trial-and-error-hacktoberfest-2022-3igh
3. https://dev.to/saminarp/how-muay-thai-and-powerlifting-made-me-a-better-programmer-hacktoberfest-wrap-up-46g0

***


#### [Ririio](https://github.com/Ririio/) - Mario Leonardo

##### Issues

1. https://github.com/JesseRWeigel/battlemath/pull/76
2. https://github.com/harshmangalam/hydrogen-solidjs-client/issues/64
3. https://github.com/ShivamKun/Sakamoto/issues/95
4. https://github.com/JesseRWeigel/battlemath/issues/95

##### Pull Requests

1. https://github.com/JesseRWeigel/battlemath/pull/76
2. https://github.com/harshmangalam/hydrogen-solidjs-client/pull/69
3. https://github.com/ShivamKun/Sakamoto/pull/97
4. https://github.com/JesseRWeigel/battlemath/pull/96

##### Blog Posts

1. https://dev.to/ririio/hacktoberfest-week-1-218e
2. https://dev.to/ririio/hacktoberfest-week-2-461n
3. https://dev.to/ririio/hacktoberfest-week-3-3990
4.

***

#### [NeilAn99](https://github.com/NeilAn99) - Neil An

##### Issues

1. https://github.com/seths10/Quotes-Generator/issues/18
2. https://github.com/makoteq/metaxa/issues/23
3. https://github.com/AnkitaMalik22/devmate/issues/94
4. https://github.com/ayoayco/astro-reactive-library/issues/162

##### Pull Requests

1. https://github.com/seths10/Quotes-Generator/pull/21
2. https://github.com/makoteq/metaxa/pull/24
3. https://github.com/AnkitaMalik22/devmate/pull/99
4. https://github.com/ayoayco/astro-reactive-library/pull/164

##### Blog Posts

1. https://dev.to/neilan99/my-first-pr-for-hacktoberfest-b9d
2. https://dev.to/neilan99/my-second-pr-for-hacktoberfest-4geh
3. https://dev.to/neilan99/my-third-hacktoberfest-pr-823
4. https://dev.to/neilan99/my-fourth-hacktoberfest-pr-4oni
5. https://dev.to/neilan99/hacktoberfest-recap-1ll5

***

#### [SerpentBytes](https://github.com/SerpentBytes) - Taimoor Dawami

##### Issues

1. https://github.com/withfig/autocomplete/issues/1535
2. https://github.com/Seneca-CDOT/telescope/issues/3614
3. https://github.com/Seneca-CDOT/telescope/issues/3692
4. https://github.com/lostdesign/linked/issues/160

##### Pull Requests

1. https://github.com/withfig/autocomplete/pull/1569
2. https://github.com/Seneca-CDOT/telescope/pull/3691
3. https://github.com/Seneca-CDOT/telescope/pull/3722
4. https://github.com/lostdesign/linked/pull/187

##### Blog Posts

1. https://dev.to/tdaw/hacktoberfest-week-1-first-time-contributions-30el
2. https://dev.to/tdaw/hacktoberfest-fixing-a-ui-bug-40eh
3. https://dev.to/tdaw/hacktoberfest-pr-3-improving-documentation-3kg
4. https://dev.to/tdaw/hacktoberfest-wrap-up-minor-contribution-to-linked-196o
5. https://dev.to/tdaw/hacktoberfest-sum-up-4cfe

#### [Wonkeun No](https://github.com/Genne23v) - Wonkeun No

##### Issues

1. https://github.com/materializecss/materialize/issues/118
2. https://github.com/react-tags/react-tags/issues/500
3. https://github.com/johannesjo/super-productivity/issues/2301
4. https://github.com/nocodb/nocodb/issues/3441

##### Pull Requests

1. https://github.com/materializecss/materialize/pull/290
2. https://github.com/react-tags/react-tags/pull/880
3. https://github.com/johannesjo/super-productivity/pull/2303
4. https://github.com/nocodb/nocodb/pull/4091

##### Blog Posts

1. https://dev.to/genne23v/first-trial-of-real-open-source-contribution-2bb2
2. https://dev.to/genne23v/learning-open-source-community-4nji
3. https://dev.to/genne23v/take-some-time-to-learn-features-and-code-before-making-any-change-to-open-source-project-1ddj
4. https://dev.to/genne23v/my-reasons-why-i-should-do-open-source-project-1nod

***

#### [rudychung](https://github.com/rudychung) - Rudy Chung

##### Issues

* https://github.com/ACM-VIT/golly-bot/issues/59
* https://github.com/gregrickaby/reddit-image-viewer/issues/391
* https://github.com/gregrickaby/reddit-image-viewer/issues/409
* https://github.com/JianLoong/word-cloud-generator/issues/4

##### Pull Requests

1. https://github.com/ACM-VIT/golly-bot/pull/60
1. https://github.com/gregrickaby/reddit-image-viewer/pull/407
1. https://github.com/gregrickaby/reddit-image-viewer/pull/413
1. https://github.com/JianLoong/word-cloud-generator/pull/13

##### Blog Posts

1. https://dev.to/rudychung/my-first-hacktoberfest-pr-5ec2
1. https://dev.to/rudychung/my-second-hacktoberfest-pr-138l
1. https://dev.to/rudychung/my-third-hacktoberfest-pr-4150
1. https://dev.to/rudychung/my-fourth-hacktoberfest-pr-4amf
1. https://dev.to/rudychung/my-hacktoberfest-recap-mc2

***

#### [sfrunza13](https://github.com/sfrunza13) - Stefan Frunza

##### Issues

* https://github.com/Clueless-Community/web-ui-kit/issues/6
* https://github.com/sindresorhus/caprine/issues/1932
* https://github.com/IndigoWizard/wildfire-burn-severity/issues/2
* https://github.com/gregrickaby/reddit-image-viewer/issues/410

##### Pull Requests

1. https://github.com/Clueless-Community/web-ui-kit/pull/25
2. https://github.com/sindresorhus/caprine/pull/1933
3. https://github.com/IndigoWizard/wildfire-burn-severity/pull/3
4. https://github.com/gregrickaby/reddit-image-viewer/pull/414

##### Blog Posts

1. https://dev.to/sfrunza13/hacktoberfest-2fin
2. https://dev.to/sfrunza13/more-hacktobing-1e78
3. https://dev.to/sfrunza13/almost-hacktover-34ek
4. https://dev.to/sfrunza13/hacktoverfest-4kg
5. https://dev.to/sfrunza13/hacktoverview-3lmk

***

#### [LostButton](https://github.com/LostButton) - Chan Dinh (Oscar) Phu

##### Issues

* https://github.com/ShravaniAK/noter-js/issues/2
* https://github.com/BhaktaGopal/online_Dictionary/pull/15
* https://github.com/vedant-jain03/certificate-generator/issues/7
* https://github.com/Mukundan314/dcall/issues/1

##### Pull Requests

1. https://github.com/ShravaniAK/noter-js/pull/18
2. https://github.com/BhaktaGopal/online_Dictionary/issues/10
3. https://github.com/vedant-jain03/certificate-generator/pull/19
4. https://github.com/Mukundan314/dcall/pull/2

##### Blog Posts

1. https://dev.to/lostbutton/hacktoberfest-first-plmrg-1f3f
2. https://dev.to/lostbutton/hacktoberfest-week-2-1hna
3. https://student.blog.com/hacktoberfest-week-three
4. https://dev.to/lostbutton/hacktoberfest-week-4-m05 
5. https://dev.to/lostbutton/hacktoberfest-finale-2l2h

***

#### [P-DR0ZD](https://github.com/P-DR0ZD) - Piotr Drozd

##### Issues

1. https://github.com/mcruzdev/free-programming-ebooks/issues/7
2. https://github.com/dzikoysk/reposilite/issues/1604
3. https://github.com/AnkitaMalik22/devmate/issues/35
4. https://github.com/cuttle-cards/cuttle/issues/183

##### Pull Requests

1. https://github.com/mcruzdev/free-programming-ebooks/pull/8
2. https://github.com/dzikoysk/reposilite/pull/1607
3. https://github.com/AnkitaMalik22/devmate/pull/69
4. https://github.com/cuttle-cards/cuttle/pull/184

##### Blog Posts

1. https://dev.to/pdr0zd/hacktoberfest-week-1-4fi1
2. https://dev.to/pdr0zd/hacktober-fest-week-2-3ol8
3. https://dev.to/pdr0zd/hacktoberfest-week-3-17go
4. https://dev.to/pdr0zd/hacktoberfest-week-4-27l0

***

#### [Eakam1007](https://github.com/Eakam1007) - Eakampreet Singh

##### Issues

* https://github.com/Seneca-CDOT/telescope/issues/3535
* https://github.com/AppFlowy-IO/AppFlowy/issues/1345
* https://github.com/mgreiler/se-unlocked/issues/112
* https://github.com/Seneca-CDOT/telescope/issues/3687

##### Pull Requests

1. https://github.com/Seneca-CDOT/telescope/pull/3702
1. https://github.com/AppFlowy-IO/AppFlowy/pull/1403
1. https://github.com/mgreiler/se-unlocked/pull/172
1. https://github.com/Seneca-CDOT/telescope/pull/3751

##### Blog Posts

1. https://dev.to/eakam/hacktoberfest-part-1-4kaf
1. https://dev.to/eakam/hacktoberfest-part-2-jl5
1. https://dev.to/eakam/hacktoberfest-part-3-2fg2
1. https://dev.to/eakam/hacktoberfest-part-4-15eb
1. https://dev.to/eakam/hacktoberfest-recap-bli

***

#### [Myrfion](https://github.com/myrfion) - Tymur Levtsun

##### Issues

* https://github.com/narze/react-useless/issues/153
* https://github.com/ufosc/Club_Website_2/issues/55
* https://github.com/distributeaid/distributeaid.org/issues/815
* https://github.com/OrcaCollective/techbloc-directory/issues/21

##### Pull Requests

1. https://github.com/narze/react-useless/pull/158
1. https://github.com/ufosc/Club_Website_2/pull/57
1. https://github.com/distributeaid/distributeaid.org/pull/818
1. https://github.com/OrcaCollective/techbloc-directory/pull/22

##### Blog Posts

1. https://dev.to/myrfion/hacktoberfest-part-1-made-useless-stuff-3loa
1. https://dev.to/myrfion/hacktoberfest-part-2-made-something-small-and-usefull-1j74
1. https://dev.to/myrfion/hacktoberfest-part-3-some-e2e-tests-46b8
1. https://dev.to/myrfion/hacktoberfest-part-4-final-contribution-n1l

***

[a-parris21](https://github.com/a-parris21) - Arryell Parris

Issues
- https://github.com/Aatmaj-Zephyr/Basic-memory-game/issues/104
- https://github.com/Diptenusarkar/html.org.in/issues/69
- https://github.com/Diptenusarkar/html.org.in/issues/70
- https://github.com/mgreiler/se-unlocked/issues/132

Pull Requests
- https://github.com/Aatmaj-Zephyr/Basic-memory-game/pull/105
- https://github.com/Diptenusarkar/html.org.in/pull/71
- https://github.com/Diptenusarkar/html.org.in/pull/73
- https://github.com/mgreiler/se-unlocked/pull/179

Blog Posts
- https://dev.to/aparris21/-release-02-pr-1-3g0o
- https://dev.to/aparris21/release-02-pr-2-1il2
- https://dev.to/aparris21/release-02-pr-3-376g
- https://dev.to/aparris21/release-02-pr-4-44pi

***

