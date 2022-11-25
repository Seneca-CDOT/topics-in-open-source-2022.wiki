# Lab 8

## Due Date

Friday November 11 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of Automated Testing.  Software testing is a huge subject, and should really be its own course (or multiple courses!).  Learning to write good test cases, and more, learning to write testable code, takes a lot of practice. It takes experience to understand many of the ways that software can fail, and how to defend against it.

Testing helps a large community of developers (or even a single developer) keep a piece of software evolving in the right direction.  Without tests, it's easy to break existing code, introduce unexpected bugs, or ignore important edge cases.  At first, testing our software manually seems feasible.  However, manual approaches quickly break down as the software grows in size and complexity.

**NOTE: I highly recommend watching this week's video lectures before you start this lab.**

This lab will help you learn to work with and set up the following:

- general concepts and terminology of software testing
- unit testing and integration testing

For this lab you will are asked to work on your SSG project.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Choose and Set Up a Testing Framework

Begin by doing some research to choose a testing framework to use in your project.  Sometimes the language or libraries you use will dictate an obvious choice.  Other times you need to decide among a series of options.  For this lab, I would recommend that you choose the most obvious/popular choice for your language/platform.  This will help you find examples, documentation, and StackOverflow responses to questions you might also have.

Here are some suggested resources for picking your testing framework:

* Node.js: use one of Jest, Mocha, etc. see [The Best Testing Tools for Node.js](https://developer.okta.com/blog/2020/01/27/best-nodejs-testing-tools)
* Python: use one of pytest, nose, unittest, etc. see [Getting Stated with Testing in Python](https://realpython.com/python-testing/)
* Java: JUnit is probably the most popular, but you can try something else if you want, see [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/)
* C#: use one of xUnit, NUnit, MSTest, etc. see [Testing in .NET](https://docs.microsoft.com/en-us/dotnet/core/testing/)
* Go: use the standard library's `testing` package, and/or add Testify for assertions, etc. see [Exploring the landscape of Go testing frameworks](https://bmuschko.com/blog/go-testing-frameworks/)

Once you have made your choice, **create a `testing` branch and set up your framework**.  Read the documentation for your chosen framework.  You might also find it helpful to look at other open source projects that are similar to your project and use this framework.

When you are able to run the test framework in your project, commit your work to the `testing` branch and proceed to the next step.

## Step 2: Write Your First Test

Choose the simplest area of your code that you can to begin testing.  I would recommend choosing a basic function or method that you can use to write unit tests.  Follow the guidelines for your chosen testing framework to add a new test file for this function and add some test cases.

In your test cases, consider the following:

- If the function accepts multiple arguments, create separate test cases for the various combinations of arguments.  For example, if the function accepts a string and an optional boolean, you should have a test case for a string being passed *with* the boolean argument, and another for the case that it is omitted.
- Consider the code paths through your function.  Do you have any conditionals (`if` statements, ternary operators, etc.)?  If so, make sure you write test cases that cover all pathways through your code.  Typically this means passing different types of data to the function, result in specific choices being made within the function's implementation.
- Consider the possible "good" values your function might accept.  If it takes a number, what does a valid number look like?  Write cases for these "good" values.  Try not to repeat the same code over and over again (e.g., don't write a test for 7, 8, and 9, since they all do essentially the same thing).
- Consider the possible "bad" values your function might encounter.  If you accept a reference to an object, what happens if you get `null` instead?  If you accept an array, what happens if the array is empty?  If you accept a string, what happens if it is empty?  What happens if properties are missing on an object?  Try to think like a pessimist and consider all the ways the world might conspire to break your function.
- Consider the proper return type of your function (if any).  Given a particular set of input, what do you expect to get back?  Write test cases that cover all possible "good" return values.
- Consider any extreme error cases.  For example, does your function `throw` in certain conditions?  Write test cases that cause it to throw, and check that it did.  Make sure your function fails in the way you expect.

Even a small function will often have a half-dozen or more test cases that are necessary in order to prove that it works as expected.  Try not to go overboard and write too much testing code; but find a balance, such that you know your function works for the cases you've considered.

Run your test runner and make sure that your test is executed.  Did any tests fail?  Fix the tests or code (or both) so that things work as you expect.  Do no tests fail?  Try changing your function to confirm that the tests do in fact fail when things break.

After you are satisfied that things work, run your tests one last time to make sure everything passes, then commit your work to the `testing` branch and proceed to the next step.

## Step 2b: (Optional) Test Runner Improvements

Running your tests can become tedious if you have to always run every test.  What if you are working on a particular file/function, and want to run a single test over and over again while you fix a bug?

Find a way to run a single test or test file.

Find a way to have your test runner ***watch*** for changes and run tests automatically when the test or source code is updated.

Document how to do both of these in your `CONTRIBUTING.md` file.

## Step 3: Test the Core of your SSG

Your SSG is designed to read text files and produce HTML.  You should write at least one test that takes a simple piece of text and runs it through your parser, producing HTML output.  One way to look at this kind of test is: given input `A`, calling function `f(A)` should produce output `B`. We can write lots of little tests like this, once we get the hang of it, in order to test various edge cases (e.g., text with a title, text with a paragraph, text with no title, ...).

Writing this test might require you to restructure your existing code: your program is currently designed to be run as a CLI tool, manually by a person.  However, when we write tests, we usually want to work with classes, objects, or functions automatically in code.  If you write your code so that it is broken up into functions/classes that can be included in your tests, it makes it easier to write tests.  For example, instead of working directly with the CLI parser, you might use the functions that parse and generate HTML directly in your tests.

A central question that good developers ask of their code is, "How will I test this?"  Often the answer requires refactoring in order to break up large pieces of code and expose the bits that we need to access in tests.

Remember: tests should be small.  Don't write a test that tests ***everything***.  Slowly work toward testing everything by testing all the little things one by one.  Eventually you'll have covered everything.

## Step 4. Update Developer Docs to Include Testing Details

Update your project's `CONTRIBUTING.md` file to include information about running your test framework and how you want people to organize and write tests in your project.  The easier you make it for developers to include tests, the more likely it is that they will.

## Step 5: (Optional) Add Code Coverage Analysis

It's important to make sure that you are including test cases for as many code paths as possible.  However, how do you know when you're done?  How many test cases are enough? 10? 100? 1000!?

The truth is "it depends."  Instead of guessing we need a way to analyze our tests and implementation code, and determine how much coverage we have; that is: how much of our implementation is being executed during our test run, and more importantly, which parts are being missed?  If we know the lines that are being missed, writing a test to add coverage is often fairly trivial (e.g., an `if-else` block that checks for a variable being `true` or `false` might only require us to pass `false` as an argument).

Research a code coverage approach for your chosen testing framework.  There isn't one way to do this for all programming languages, so you'll need to find the appropriate tools to use and integrate with your project.  You should be able to run a script or command and have a coverage report generated for you.  This might be plain text or an HTML file or something else.  Typically we do **not** include this report in git (i.e., add a [`.gitignore` file](https://git-scm.com/docs/gitignore) and include the filename(s) or folder(s) to exclude), since the coverage information is generated.

When you are able to run your coverage command/script and generate a report, determine if there are any obvious test cases you should add for your two test cases above.  Did you miss any code paths?  Are any lines of code being missed?

## Step 6: Merge testing to master

When you're done, **squash and merge** your `testing` branch into your main branch.  This means doing something like the following:

```sh
# switch to the testing branch
$ git checkout testing
# do an interactive rebase on master and squash your commits into a single commit
$ git rebase master -i
# switch over to the master branch 
$ git checkout master
# merge the testing branch into master doing a fast-forward merge (no merge commit)
$ git merge --ff-only testing
# push this new work up to GitHub
$ git push origin master
```

Once you have confirmed that all of your testing code and tests have been included on your project's `master` branch on GitHub, you can proceed to the next step.

## Step 7: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which testing framework/tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did you learn while writing your test cases?  Did you have any "aha!" moments or get stuck?
- Did your tests uncover any interesting bugs or edge cases?
- What did you learn from this process?  Had you ever done testing before?  Do you think you'll do testing on projects in the future?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Testing commit |
|---------------|-------------------------|----------------|
| Denes Adam Dolhay | https://dev.to/dadolhay/osd600-lab8-2dfp | [1c97eeb](https://github.com/dadolhay/dadolhay-ssg/commit/1c97eeb72251c038b96f70d4d5296f353e949a6a) |
| Maxim Nosov | https://dev.to/mnosov622/testing-the-tool-4kp | [a8d6a9c](https://github.com/mnosov622/simple-ssg1/commit/a8d6a9c34e4fbded324f5abe470c3365db329a96) | 
| Mario Leonardo | https://dev.to/ririio/working-with-jest-framework-5777 | [456c12c](https://github.com/Ririio/ririio-ssg/commit/456c12c83d193f1039864a25b759497fa1405361) | 
| Piotr Drozd | https://dev.to/pdr0zd/adding-tests-to-my-ssg-1e1c | [755a190](https://github.com/P-DR0ZD/pdrozd-ssg/commit/755a190c581a4134f7a536cd98e73ec26986394b) | 
| Stefan Frunza | https://dev.to/sfrunza13/testing-4p15 | [125c19f](https://github.com/sfrunza13/SiteGenerationTool/commit/125c19fffe81da98275cf95b4cab29178e7221f1) | 
| Tong Liu | https://dev.to/liutng/a-reflect-for-lab-8-163p | [4a4cb2e](https://github.com/liutng/SSGifier/pull/18/commits/4a4cb2efc16605a3a899abf7fcf5b45c5225be5c)
| Chan Dinh (Oscar) Phu | https://dev.to/lostbutton/javascript-testing-193h | [4f1b2e7](https://github.com/LostButton/my-button-ssg/commit/4f1b2e742c932c72ee8441adc77992fe0d8fa841) | 
| Artem Tanyhin | https://dev.to/devils2ndself/unit-testing-in-go-cd7 | [9f25af0](https://github.com/devils2ndself/SSGo/commit/9f25af0576db112f69f894bec71bbf8a25c5f187) |
| Neil An | https://dev.to/neilan99/adding-tests-to-my-ssg-j82 | [ce3f6358](https://github.com/NeilAn99/nan1-ssg/commit/ce3f6358ff0605a99b57fc9d124b8372ef4f265d) |
| Wonkeun No | https://dev.to/genne23v/adding-unit-testing-to-openssg-1adh | [a3efdc9](https://github.com/Genne23v/OpenSSG/commit/a3efdc9f68b713306acb1537e1f8c444b123299f) |
| Chen-Yuan Chu | https://dev.to/cychu42/1-2-3-testing-setting-up-tests-27dk | [41e33fc](https://github.com/cychu42/staticSiteCon/commit/41e33fc98866a83728983cc13bab5d2f3ee734a4) |
| Rudy Chung | https://dev.to/rudychung/osd600-lab-8-1a0i | [e2354a29](https://github.com/rudychung/SauSaGe/commit/e2354a294b7d7b10cce5a0857e6162ecf542a3df) |
| Anshul Gandhi | https://dev.to/anshul137/dps909-blog-lab-8-automated-testing-4kgf | [0347f5c](https://github.com/anshul137/ag-ssg/commit/0347f5c4afbd53df748ed19e804786341bd1e8c2#diff-e07d531ac040ce3f40e0ce632ac2a059d7cd60f20e61f78268ac3be015b3b28f) |
| Ivan Gabrovsky | https://blogforwebdevelopment.blogspot.com/2022/11/lab-8-blog.html | [c26f184](https://github.com/IvaniGabrovsky/text-ssg-tool/commit/c26f1841cb13d140ff4a42ced2927e80ece0ae02) |
| Alexander Samaniego | https://dev.to/alexsam29/dps909-blog-lab-8-testing-j2a | [dff551f](https://github.com/alexsam29/ssg-cli-tool/commit/dff551f7690bf7caaa3db6902b934145df401853) |
| Eakampreet Singh | https://dev.to/eakam/adding-automated-tests-to-rostgen-5858 | [a5d6d21](https://github.com/Eakam1007/rost_gen/commit/a5d6d215fb0ae1675473a250ddf347b7415d124b) |
| Batuhan Ipci | https://dev.to/batunpc/c-unit-testing-with-catch2-20af | [d7fec47](https://github.com/batunpc/palpatine/commit/d7fec47a35ab27337d8475af67c131f522e820b3) |
| Gulnur Baimukhambetova | https://dev.to/gulyapulya/javascript-testing-with-jest-5cke | [4ede6fa](https://github.com/gulyapulya/SSGulnur/commit/4ede6fa355bc9f241a4d4dcea5fff1393b10b8fe) |
| Samina Rahman Purba | https://dev.to/saminarp/unit-testing-python-code-with-the-unittest-framework-21d8 | [ec658f8](https://github.com/saminarp/rwar/commit/ec658f89a399fd795991f2e38578f2544e0a309e) |
| Tymur Levtsun | https://dev.to/myrfion/making-sure-izyum-is-fresh-1fmo | [cf78d84](https://github.com/Myrfion/izyum/commit/cf78d84ee794f33844e4e3d9d66b08c6fe2cceaa) |
| Taimoor Dawami | https://dev.to/tdaw/adding-tests-for-esm-using-jest-framework-1nao | [7b9d16](https://github.com/SerpentBytes/siteit/commit/7b9d16619e709cca4f89d4cbda9a502e5cde4013)|

