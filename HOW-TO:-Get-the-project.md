Some of you might be unfamiliar with the git procedure. Here is some help to get Fusee with its submodules (currently one).

First, install Git (you can get it here: http://git-scm.com/). Then, use the Git bash to do the following:

* Navigate into a folder, where Fusee should be placed (e.g. **cd C:\projects**).
* Clone the repository with **git clone <nowiki>https://github.com/FUSEEProjectTeam/Fusee.git</nowiki> -b develop**.
* With **git submodule init** submodules will be initialized and displayed within the bash.
* Use **git submodule update** to get the submodules.
* Navigate into the submodule and switch to the master branch with **git checkout master**.

Now you are ready to open the solution and build the project.