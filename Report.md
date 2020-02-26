# Report for assignment 4

## Project

Name: Jabref

URL: https://github.com/JabRef/jabref

JabRef is an open-source, cross-platform citation and reference management tool.

## Onboarding experience

> Did it build and run as documented?
* Yes.
    
> See the assignment for details; if everything works out of the box,
there is no need to write much here. If the first project(s) you picked
ended up being unsuitable, you can describe the "onboarding experience"
for each project, along with reason(s) why you changed to a different one.

> Did you have to install a lot of additional tools to build the software?
* No, the project used a gradle wrapper which took care of the different dependencies. The only thing we had to supply on our own was Java 13. 

> Did the build conclude automatically without errors?
* The build passed without errors.

> How well do examples and tests run on your system(s)?
* All tests concluded without errors on Linux and Windows, while one single test failed on mac. 

We also investigated a number of other projects, but other main contestors to Jabref was Zulip and Youtube-dl. Zulip was discarded, since it was not possible to run it locally, while Youtube-dl was deemed a bit too unstructured in it's dealings with issues (a lot of them where requests from users). 


## UML class diagram and its description

Optional (point 1): Architectural overview.

Optional (point 2): relation to design pattern(s).

## Selected issue(s)

### Integrate ShortScience #6015
Title: Integrate ShortScience #6015

URL: https://github.com/JabRef/jabref/issues/6015

Summary in one or two sentences
* To integrate ShortScience which is a web page that provides user written summaries of papers.

#### Requirements affected by functionality being refactored

Optional (point 3): trace tests to requirements.

#### Existing test cases relating to refactored code

#### Test results

Overall results with link to a copy or excerpt of the logs (before/after
refactoring).

#### Patch/fix

The fix can be copied or linked to (git diff).

Optional (point 4): the patch is clean.

Optional (point 5): considered for acceptance (passes all automated checks).

### Integrate BibSonomy #5888
Title: Integrate BibSonomy #5888

URL: https://github.com/JabRef/jabref/issues/5888

Summary in one or two sentences
* To integrate BibSonomy.org which is a tool to collect bibliopgrahic information.

#### Requirements affected by functionality being refactored

Optional (point 3): trace tests to requirements.

#### Existing test cases relating to refactored code

#### Test results

Overall results with link to a copy or excerpt of the logs (before/after
refactoring).

#### Patch/fix

The fix can be copied or linked to (git diff).

Optional (point 4): the patch is clean.

Optional (point 5): considered for acceptance (passes all automated checks).

### Keyboard shortcuts for data entry/editing [#6017](https://github.com/JabRef/jabref/issues/6017)
Title: Keyboard shortcuts for data entry/editing #6017

URL: https://github.com/JabRef/jabref/issues/6017

Summary in one or two sentences
* Add Emacs keyboard shortcuts when editing data in the program. This was implemented in previous versions 3.X.X but was removed in the project refactoring.

#### Requirements affected by functionality being refactored

Optional (point 3): trace tests to requirements.

#### Existing test cases relating to refactored code

#### Test results

Overall results with link to a copy or excerpt of the logs (before/after
refactoring).

#### Patch/fix

The fix can be copied or linked to (git diff).

Optional (point 4): the patch is clean.

Optional (point 5): considered for acceptance (passes all automated checks).

## Effort spent

For each team member, how much time was spent in

1. plenary discussions/meetings;

2. discussions within parts of the group;

3. reading documentation;

4. configuration and setup;

5. analyzing code/output;

6. writing documentation;

7. writing code;

8. running code?

For setting up tools and libraries (step 4), enumerate all dependencies
you took care of and where you spent your time, if that time exceeds
30 minutes.

## Overall experience

What are your main take-aways from this project? What did you learn?

Optional (point 6): How would you put your work in context with best software engineering practice?

Optional (point 7): Is there something special you want to mention here?