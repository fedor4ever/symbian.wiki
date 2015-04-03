Install cygwin with git and hg

Run from cygwin:
* cd
* git clone git://repo.or.cz/fast-export.git
* git init git_repo
* cd git_repo
* ~/fast-export/hg-fast-export.sh -r /path/to/old/mercurial_repo
* git checkout HEAD
* git push --all origin

If get error "Error: repository has at least one unnamed head:" try:
* ~/fast-export/hg-fast-export.sh -r /path/to/old/mercurial_repo --force
