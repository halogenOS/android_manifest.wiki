_You can view a copy of this as HTML [here](http://halogenos.org/management/ProjectStandards.html) (Might not be up-to-date. Always refer to this wiki.)_

**Introduction**

As a quickly growing project a lot of responsibility and care has to be taken. We want to unify all our standards in one place, letting all participants, whether as team member, contributor or leader, follow a set of rules in order to strive for a long-living professional-looking project with a friendly and organized atmosphere.

**Contribution standards**

For team members as well as contributors from outside there are a few standards that should be met on all changes:

* Keep authorship as much as possible. If you are cherry-picking commits from other projects, make sure you don’t change the author.
* Correct your mistakes. If you made a mistake, be it a typo, wrong authorship, or an error in code, correct it.
* Use our [Code Review system](https://review.halogenos.org/). Upload your commits there for us to review your changes, suggest improvements and give our opinion about it. We will try to do that as soon as possible.
* Write clear commit messages if necessary. If a commit is not self-explanatory (e. g. translations, correction of grammar/typos, …) or does require further explanation in order to be understood, explain in the commit message body what you did, why you did it, what it affects and how you tested it. That allows everyone to better understand what a commit does.
* Do not force push unless it is really necessary. Create a backup branch before doing so.

As for the code style, following code style standards apply:

* Use AOSP-conforming code style.
* Avoid trailing whitespaces
* Use the indentation type of the file that you are editing. If Tabs are used, do so as well. Although we do prefer spaces over tabs, you are not required to do so.
* Do not exceed the 80-character line length limit if possible

For participants who have full access (read, write, bypass/admin) on our Code Review server, following rules apply:

* Do not bypass code review for changes to the platform source (repositories such as device, kernel and vendor trees are excluded)
* Do not abandon others’ changes without an explanation
* At least one reviewer gives +2, additionally at least one reviewer gives+1 for the Code-Review label **and** at least one reviewer gives +1 for the Verified label before submitting.
* Set the Submit Type to Rebase if Necessary when creating a new project.
* **Always** push to Gerrit if the project is mirrored to GitHub unless the server is not reachable or out of function and your change has priority (prioritized changes are critical bugfixes, crash fixes, build error fixes, etc.), however, before doing so talk to your colleagues about the change or push it to a separate branch/repository before pushing to the main branch. As soon as the server is reachable or working again, push your changes to Gerrit as soon as possible because Gerrit will overwrite them on GitHub on startup.

For upstream merges following rules apply (these have higher priority than any of the rules and standards above. If one of the following rules would violate any of the rules and standards above this, the violated part of the affected rule/standard is not valid for upstream merges):

* Push upstream merges on top of the current HEAD **bypassing** Code Review to a separate branch in the format staging/XOS-version-upstream. Version corresponds to the currently supported version. Upstream corresponds to the upstream name, such as AOSP or CAF. Delete the branch as soon as it has been merged into the main branch. If the branch already exists, either wait for it to be deleted or append a number, for example staging/XOS-8.0-aosp-2.
* Make sure you built the ROM along the upstream changes at least once and tested for general functionality before merging into the main branch.

**Standards in the Team**

When criticising, do it constructively. Don’t say random things that don’t make sense. Talk about things you don’t like in a friendly manner. Try finding a solution to problems instead of complaining about it all the time. When pointing out a mistake, do so in a reasonable and understandable matter. Everyone makes mistakes and don’t hate someone just because he is pointing out your mistakes.

**Official releases**

Official release builds must be built on one of the team members’ or authorized maintainers’ machines and must represent the exact state of the public sources as of the point of time the build was launched. This measure is taken to make sure no unapproved or unwanted changes have been included without prior permission/approval.


**Hierarchy of the Team, Contributors and Maintainers**

The core team consists of following people:
* Neil Agarwal - Project Founder, Lead Developer and Authorized Maintainer
* Simão Gomes Viana - Project Co-Founder, Lead Developer and Authorized Maintainer
* Harsh Shandilya - Lead Developer and Authorized Maintainer
* Hunter Ashton - Code Review Server Maintainer and Developer
* Kees Sonnema - Web Developer, Graphics-/Web Designer
* Jeremiah Weaver - Graphics Designer and Animation Creator
* Sewer - Graphics Designer

The **so-called "XOS Family"** consists of the core team, some testers, contributors, influential people and more:
* Stefan Pruneanu - Veteran OnePlus 2 tester
* Daniel Villalobos - Veteran OnePlus 2 tester
* Leon - Veteran Ex-OnePlus 2 tester, OnePlus 5 tester
* Paul Larsen - Veteran Ex-OnePlus 2 tester, beer lover and future OnePlus 5 tester
* Christian - Veteran Ex-OnePlus 2 tester, future OnePlus 5 tester
* Yousvel Lormeus - Cool OnePlus 2 tester
* Arron Williams - Long-term OnePlus 2 tester and Tim Cook lover
* ...and more

**Lead Developers** should have read/write/bypass permissions on the Code Review server and be listed on the list of people on the GitHub organization.

**Authorized Maintainers** should have read/write/bypass permissions on their device-specific trees.

**Contributors** are people who do changes from outside.

**Official Maintainers** have the responsibility of frequently (= as much as possible) maintaining device-specific trees. Usually official maintainers are also authorized maintainers and must fulfill specific prerequisites.

The team as a whole consists of the core team, platform and app developers as well as authorized maintainers.

Currently authorized maintainers:
* Neil Agarwal: Nexus 5 (hammerheadcaf), Motorola Moto G4 2016 (athene)
* Simão Gomes Viana: OnePlus 2 (oneplus2), OnePlus 5 (cheeseburger)
* Harsh Shandilya: Yu Yunique (jalebi)

**Upstream**

We base our work off the Android Open Source Project. From 8.0 on, merging CAF is not required and should only be done where necessary.

As upstream revision for AOSP, we use the latest international tag in the format of android-..._r…

As upstream revision for CAF, on 7.1, we use the LA.UM line of the latest MSM SD800-series SoC.
From 8.0 onwards, we use the LA.UM tags of the latest SoC.

The manifest is based off AOSP.
