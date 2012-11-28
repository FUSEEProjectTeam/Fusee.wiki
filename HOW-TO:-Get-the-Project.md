Some of you might be unfamiliar with the git procedure. Here is some help to get the Project with its submodules (currently one).

Beforhand you should have installed a Git tool,  (You can get it here: http://git-scm.com/) Use the Git Bash to do the following:

* Navigate into your project folder, where Fusee should be placed. E.g. **cd C:projects**. (You will get Fusee inside a containing folder.)
* Clone the repoitory with **git clone <nowiki>https://github.com/FUSEEProjectTeam/Fusee.git</nowiki> -b develop**.
* With **git submodule init** submodules will be initialized and displayed within the bash.
* Use **git submodule update** to get the submodules.
* Navigate into the submodule (as displayed obove) and switch branch to master with **git checkout master**.

Now you are ready to open the solution and build the project.