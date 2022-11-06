# Lab 6

## Due Date

Friday October 28 by Midnight.

NOTE: you have an extra week to complete this lab, which is also longer than previous labs. Please don't leave it until the last minute.  Start it now and iterate on it over the next few weeks.

## Overview

Over the next two weeks, we are going to extend our SSG projects by exploring the features of a popular SSG, [Docusaurus](https://docusaurus.io/).  We'll also use this lab in order to learn how Docusaurus works. Seneca is in the process of converting all of our C/C++ curriculum to an [OER](https://en.wikipedia.org/wiki/Open_educational_resources) version based on Docusaurus, and in the second half of the course, you'll have a chance to contribute to this project.

[Docusaurus](https://docusaurus.io/) is a React-based static site generator [built and maintained by Facebook](https://github.com/facebook/docusaurus).  It helps projects document their technology for users and developers, without having to put a lot of effort into creating a full website. Lots of projects use Docusaurus for their project documentation, for example [Jest](https://jestjs.io/), [Redis](https://developer.redis.com/), [creact-react-app](https://create-react-app.dev/), [Home Assistant](https://developers.home-assistant.io/), [React Native](https://reactnative.dev/), and [many more](https://docusaurus.io/showcase).

This lab will help you practice the following:

- setting up and learning the Docusaurus project for a documentation site
- evaluating existing open source projects for inspiration and ideas when building your own solutions
- prototyping a new feature in your SSG
- estimating and planning a change to your software
- implementing a working proof-of-concept quickly
- planning future work via Issues

## Step 1: Learning Docusaurus

Please read the [Docusaurus Docs](https://docusaurus.io/docs) and [Installation instructions](https://docusaurus.io/docs/installation). Create a new Docusaurus website and repo and publish your sample site. NOTE: you don't need to write any documentation, just learn how the tool works, get it working and hosted on your site's GitHub Pages.

When you're done, you should have two URLs:

1. A new GitHub Repo: https://github.com/{your-username}/{your-docusaurus-sample-repo}
1. A new GitHub Pages hosted Site: https://{your-username}.github.io/{your-docusaurus-sample-repo}

# Step 2: Copy a Cool Feature from Docusaurus 

Docusaurus is full of cool and interesting features. In the open source world, it's fine to copy where licenses allow it. [Docusaurus' License](https://github.com/facebook/docusaurus/blob/main/LICENSE) allows you to "use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software," as long as you accept the license.

You are asked to pick a feature of Docusaurus that you think is interesting. You are free to pick whatever feature you like based on Docusaurus, but here are some suggestions:

- Search Engine Optimization (SEO), including `meta` tags in the HTML head
- Improved Accessibility of generated HTML
- Support for React components
- [Themes](https://docusaurus.io/docs/using-themes)
- [Plugins](https://docusaurus.io/docs/using-plugins)
- Configurable [Sidebar](https://docusaurus.io/docs/sidebar) (i.e., table of contents)
- Full Markdown support (e.g., swap out your basic version for an open source library/module that does it fully)
- Syntax Highlighting for code blocks
- Search
- [Static Assets](https://docusaurus.io/docs/static-assets#referencing-your-static-asset) for images, stylesheets, etc.
- [Markdown Frontmatter](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-content-docs#markdown-frontmatter) support
- Blog posts in addition to Pages

# Step 3: Plan your Feature and File Issues

Plan out how you'll implement a prototype of this feature using GitHub Issues.  File Issues in your SSG repo to document what needs to be done and ideas on how you'll approach the work.  The smaller you can make each Issue, the easier it will be to fix them.

Next, prototype the feature in your SSG project.  Prototyping means building just enough of a feature in order to understand how the finished version might work.  It doesn't need to be 100% complete or perfect.  With a prototype, going fast is more important than being meticulous and detail oriented.

Create a branch and start implementing your code, committing to git as you knock-off various bits of the work.

When you're done, you should have something that can be squashed and merged into your default branch.  It can be a simple proof-of-concept (missing key elements), as long as it works and proves your idea.

# Step 4: File Follow-Up Issues

The chances of you being able to write the entire feature in the time you have are slim.  By the end of the two weeks, for any aspects of the feature that you can't get done, file more Issues to be fixed later on.  Challenge yourself to stay on schedule, and convert unfinished work into Issues to be solved in subsequent releases.  Figure out what you need to cut in order to ship something on time.  Shipping on time is more important than being perfect and never shipping. Software is never done, so it's important to learn to embrace the chaos of rolling releases and ongoing bug fixes. 

# Step 5: Write a Blog Post

After you're all done, write about the experience.  Here are some ideas to touch on in your post:

- How would you describe Docusaurus to a friend who has never used it before?
- What was it like to set up a Docusaurus project?
- Which feature did you decide to copy from Docusaurus?  Why did you choose it?
- How did you approach adding it to your SSG?
- How did the planning experience compare to the actual work?  How close were you in your estimation about what you could get done vs. what was left for the future?
- Talk about your prototype of the feature: what does it do?
- What are your next steps for the feature and how can people get involved to help you move it forward (e.g., issues you've filed)

Remember, make sure you include URLs to everything you discuss.

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name   | Blog Post (URL)  | Docusaurus Demo Site URL | Squashed Commit of New Feature |
|--------|------------------|--------------------------|---------------------|
| Name   | https://example.com/blog/1 | https://username.github.io/docusaurus-sample | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca) |
| Denes Adam Dolhay | https://dev.to/dadolhay/osd600-lab6-3e03 | https://dadolhay.github.io/docusaurus-sample | [9bd61e7](https://github.com/dadolhay/dadolhay-ssg/commit/9bd61e75ca8c0557aaaac9249fe2bfebdf78b778) |
| Maxim Nosov | https://dev.to/mnosov622/working-with-ssg-docusaurus-4cjc | https://mnosov622.github.io/docusaurus-sample/ | [fc79d37](https://github.com/mnosov622/simple-ssg1/commit/804e0db6142ac4b6cf028c5410bf9da71e5e0336) |
| Rudy Chung | https://dev.to/rudychung/osd600-lab-6-4gg9 | https://rudychung.github.io/docusaurus-sample | [6db44427](https://github.com/rudychung/SauSaGe/commit/6db44427d8cde3a69f3dae69eca1a814795df9a5) |
| Chen-Yuan Chu | https://dev.to/cychu42/drawing-inspiration-docusaurus-5a5j | https://cychu42.github.io/docusaurusSiteSample/ | [160620d](https://github.com/cychu42/staticSiteCon/pull/16/commits/160620d47c96d54e7619838d60b3f2dd9601d1a2) |
| Mario Leonardo | https://dev.to/ririio/implementing-a-docusaurus-feature-for-my-ssg-a3i | https://ririio.github.io/ririio-docusaurus/ | [1ed7f26](https://github.com/Ririio/ririio-ssg/commit/1ed7f26fa651c418675fe79d21909502bc43bfd3) |
| Alexander Samaniego | https://dev.to/alexsam29/dps909-blog-lab-6-full-md-support-46cf | https://alexsam29.github.io/Docusaurus-site/ | [64d95e8](https://github.com/alexsam29/ssg-cli-tool/commit/64d95e8df01aecb9b5b26228fcfe004382de0e74) |
| Artem Tanyhin | https://dev.to/devils2ndself/refactoring-ssgo-letting-old-code-go-is-kinda-sad-40ho | https://devils2ndself.github.io/docs/build/ | [563b9c5](https://github.com/devils2ndself/SSGo/commit/563b9c5534e0b6b3091199371005dc467e0e4275) |
| Batuhan Ipci | https://dev.to/batunpc/a-good-code-thief-5dnl | https://batunpc.github.io/dokku/ | [15cec061](https://github.com/batunpc/palpatine/commit/15cec061d28787c15affd477098e97d065a1c8fb) |
| Samina Rahman Purba | https://dev.to/saminarp/copying-a-feature-from-docusaurus-for-my-static-site-generator-rwar-49j6 | https://saminarp.github.io/docusaurus-demo/ | [645b553a](https://github.com/saminarp/rwar/commit/645b553ac12f0a3f622dacc6d52c4852c49ffd48) |
| Neil An | https://dev.to/neilan99/copying-a-feature-from-docusaurus-into-my-ssg-30j2 | https://neilan99.github.io/docusaurus-sample/ | [1698f9d7](https://github.com/NeilAn99/nan1-ssg/commit/1698f9d7ed13f946b1bc1591ead35d55a8a56926) |
| Ivan Gabrovsky | https://blogforwebdevelopment.blogspot.com/2022/10/lab-6-blog.html | https://ivanigabrovsky.github.io/text-ssg-tool-docs/ | [78447ae](https://github.com/IvaniGabrovsky/text-ssg-tool/commit/78447ae38511f880e3cde87e617a74689dc2ba9c) |
| Chan Dinh (Oscar) Phu | https://dev.to/lostbutton/docusaurus-179p | https://lostbutton.github.io/my-doc/ | [090f062](https://github.com/LostButton/my-button-ssg/commit/090f062c18a2c74a73670e226f6f22cd4b3a3511) |
| Piotr Drozd | https://dev.to/pdr0zd/learning-about-ssg-features-with-docusarus-146e |https://p-dr0zd.github.io/pdrozdSSG-Docusaurus/ | [eefb760](https://github.com/P-DR0ZD/pdrozd-ssg/commit/eefb760a5620a5ee753c23b25800561e46333c0f) |
| Wonkeun No | https://dev.to/genne23v/adding-full-markdown-support-and-sidebar-menu-to-my-openssg-268f | https://genne23v.github.io/docusaurus-demo | [35e29cb](https://github.com/Genne23v/wk-ssg/pull/14/commits/35e29cb6331662448d759b245a820d7d8cd47a55) |
| Tong Liu | https://dev.to/liutng/reflect-on-lab-6-3j6c  | https://liutng.github.io/docusaurus-copy/ | [72c3edb](https://github.com/liutng/SSGifier/commit/72c3edbbf5aaf397a9ba3b96b79088cf2c9d4bb5)|
| Stefan Frunza | https://dev.to/sfrunza13/docusoaring-511o  | https://sfrunza13.github.io/docusaur/ | [7435a0e](https://github.com/sfrunza13/SiteGenerationTool/commit/7435a0eeb73b46622e4c0ab0f7d9918aca75141c)|
| Eakampreet Singh| https://dev.to/eakam/adding-link-markdown-support-to-rostgen-4gce | https://eakam1007.github.io/docusaurus-sample/ | [fcb6a44](https://github.com/Eakam1007/rost_gen/commit/fcb6a44c990898cfc7ff4c3f6c3b35770d37eee2) |
| Anshul Gandhi | https://dev.to/anshul137/dps909-blog-lab-6-intro-to-docusaurus-1gnf | https://anshul137.github.io/docusaurus-sample-repo/ | [ca0f2f2](https://github.com/anshul137/ag-ssg/commit/3087bb1b1fb41790415b0c56c24b8d68d9e091a2) |
| Gulnur Baimukhambetova | https://dev.to/gulyapulya/docusaurus-first-impression-and-stealing-like-an-open-sourcer-5e8c | https://gulyapulya.github.io/docusaurus/ | [4a3a6d6](https://github.com/gulyapulya/SSGulnur/commit/4a3a6d6e6cc8ecb8981f8e892b47f76fe479d67d)|
| Taimoor Dawami | https://dev.to/tdaw/osd600-learning-docusurus-using-remarkable-to-parse-markdown-3ffi | https://serpentbytes.github.io/testing-docusaurus/ | [38fc0ab](https://github.com/SerpentBytes/siteit/commit/38fc0ab9fba1d8dec400789795e9557ffdf62d49)
| Rohan Kaicker | https://dev.to/rokaicker/osd600-lab-6-29db | https://rokaicker.github.io/SSGDocs/ | [940e4bf](https://github.com/rokaicker/StaticSiteGenerator/commit/940e4bf9c5161554d3d4f9a4c6e76ffa31c50da5)|
| Tymur Levtsun | https://dev.to/myrfion/made-markdown-parsing-great-again-567f | https://izyum-docusaurus.vercel.app/ | [91ffd299f82725815cd03f79de308d4bc772e121](https://github.com/Myrfion/izyum/commit/91ffd299f82725815cd03f79de308d4bc772e121)|