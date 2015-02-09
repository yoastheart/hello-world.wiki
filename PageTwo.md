<!---
This is an example of the copyright file header etc that should go with any file
that I produce.
Notice that
  - The content of this block is visible in the online version of this wiki page, as it
    appears in the generated HTML comments. This is actually a good feature!
  - GIT does not support $id$ and $author$ kind of keyword substitutions. The author
    of GIT considers this an idiocy and claims that SVN supports it only because RCS did :-)
-->

# Working offline on the wiki

Some experiment...

1. [Rationale](#rationale)
2. [Cloning the wiki](#cloning)
3. [Manage the clone in GitHub](#manage)

## <a name="rationale"></a> Rationale

Editing the wiki offline is a must-have feature:

* The editor performance in the browser is insufficient, at least on my end.
* A crashing browser, lost connection etc etc is a disaster whilst doing complex work!
* I am not convinced what happens (or what to do exactly) when a colleague pushes a change
  to a wiki page (or any other file) while you are editing it in the web environment.
* If - for some reason - a change MUST be done using the web editor, please first create a temporary working branch, do the changes in that branch and merge in the end. This allows GIT to keep consistency.

Let's see if I can edit this page, commit it, clone the wiki locally and work a bit further on the local machine.

## <a name="cloning"></a>Cloning the wiki

Hm, this is not that easy, as the *Clone in Desktop* button in the web editor did not do the job I expect it to do; and there are no fancy diagnostics as to what is going wrong. Might be related to security protection on my pc or not...

The only way I could get it local is using the command

git clone https://github.com/yoastheart/hello-world.wiki.git

from the command line in the Git power shell which is also installed next to the GitHub application (notice the *.wiki* infix, which corresponds to the wiki part of hello-world).

BTW: Certainly the clone operation can be done from any other GIT client as well...

## <a name="manage"></a>Manage the clone in GitHub

After this, the GitHub application still does not recognize the repository locally. Is there a way to make this happen?

After the clone, which you execute from some parent directory that will 
hold your repository, say *c:\data*

* Open the GitHub application
* Click on the top-right Star icon and select *Options*
* Change the *Clone path* (search tree) to (at least contain) your *c:\data* folder
* Select *Scan for repositories*. GitHub will find the newly cloned material.
* In the side bar on the left, the new material is classified as "Other"
  (non-GitHub) stuff, but this classification disappears after you make first actual contact with the github server using the GitHub application.