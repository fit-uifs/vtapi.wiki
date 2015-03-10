# Useful information for developers
## GIT
### Basic commands

GIT is required, including [ssh keys](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)

    git config --global user.name "Jara da Cimmrman"
    git config --global user.email "jara@email.cz"
    git init

    git clone git@github.com:fit-uifs/vtapi.git
    git status
    
    git add ./myfile.cpp
    git rm -r build/*
    git commit -a
    git push                [origin [master]]
    git pull
More on [devdaily.com](http://www.devdaily.com/git/git-cheat-sheet-git-reference-commands) or in [GitHub cheatsheet](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)

_Note that git will not ignore a file that was already tracked before a rule was added to .git/info/exclude (.gitignore) file..._

    git rm --cached myfile.cpp

### Apply executed commit also into another branch
How to **apply changes of a specific commit** from one branch **to another branch** _(assume, that `git commit` was applied to the master branch)_:

    git checkout v1.5
    git cherry-pick <sha1>

_The first command changes the local copy to branch v1.5. In the second command, &lt;sha1&gt; is the hash identifier of the specific commit (master branch), whose changes are to be applied to the v1.5 branch too._

### Change your local repository to another remote (ie. gitorious.org -> github.com)
To migrate your local repository to remote github repository (from gitorious) please use:

    git remote set-url origin git@github.com:fit-uifs/vtapi.git 

for access via SSH or

    git remote set-url origin https://github.com/fit-uifs/vtapi.git 

for access via HTTPS.

## Coding
**Be careful:** [libpqtypes](http://libpqtypes.esilo.com/) and [libpq](http://www.postgresql.org/docs/9.1/static/libpq-example.html) respectively, do not use malloc/free, but new/delete instead.

Notes:
* [Use Valgrind ...](http://valgrind.org/docs/manual/quick-start.html) [except debian nowadays.](http://bugs.debian.org/cgi-bin/bugreport.cgi?bug=632666)
* [NetBeans 6.9.1](http://netbeans.org/downloads/6.9.1/) is recomended.

### [Gengetopt](http://www.gnu.org/s/gengetopt/gengetopt.html) - config file & arguments parser
    apt-get install gengetopt
    gengetopt < vtapi.ggo

### [Autotools](http://www.openismus.com/documents/linux/building_libraries/building_libraries) - building C/C++ libraries
For developers only: You can edit configure.ac, Makefile.am, src/Makefile.am, include/Makefile.am, doc/Makefile.am and run `autogen.sh` then to build `./configure`