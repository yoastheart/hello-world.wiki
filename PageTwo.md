Some experiment...

Let's see if I can edit this page, commit it, clone the wiki locally and work a bit further on the local machine.

Hm, this is not that easy. The only way I could get it local is using the command

git clone https://github.com/yoastheart/hello-world.wiki.git

from the command line in the Git power shell (note the .wiki infix, which corresponds to the wiki part of hello-world).

After this, the GitHub application still does not recognize the repository locally. Is there a way to make this happen?

Anyway, editing offline is a must-have feature:
* The editor performance in the browser is insufficient, at least here.
* A crashing browser, lost connection etc etc is a disaster whilst doing complex work!

Aha, got it!

After the clone, which you execute from some parent directory that will 
hold your repository, say c:\data
* Open the GitHub application
* Click on the top-right Star icon and select Options
* Change the Clone path to (at least contain) your c:\data path
* Select Scan for repositories. GitHub will find the newly cloned material.
* In the side bar on the left, the new material is classified as "Other"
  (non-GitHub) stuff, but that does not seem to matter that much.