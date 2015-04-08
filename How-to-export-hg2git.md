Install cygwin with git and hg

Run from cygwin:
* cd
* git clone git://repo.or.cz/fast-export.git
* git init git_repo
* cd git_repo
* ~/fast-export/hg-fast-export.sh -r /path/to/old/mercurial_repo --force
* git checkout HEAD
* git remote add origin _remote repository URL_
* git push --all origin
