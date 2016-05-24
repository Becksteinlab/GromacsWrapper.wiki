Part of [[Preparing a release]].

## Docs on Read The Docs
http://gromacswrapper.readthedocs.org/ updates automatically from the GitHub repo. Both master and devel branches are available.

## Docs on PyPi
Legacy docs, but we try to maintain them.
```
python setup.py build_sphinx upload_docs
```

## Maintaining the online docs on github

*Outdated --- we use Read The Docs http://gromacswrapper.readthedocs.org/* (should remove or fully automate via travis)


There are probably better recipes out there to maintain the gh-pages of a project (see Stackoverflow etc...) but for the moment the [GromacsWrapper Online Documentation](http://orbeckst.github.com/GromacsWrapper/index.html) is kept up to date with the following protocol.

Have one directory with master/develop to do work and a separate one where the gh-pages branch is checked out.
    
On **master**:

1. edit the docs and commit
2. generate the sphinx docs
3. commit docs
4. push changes

On **gh-pages**: Destructive/non-history-retaining protocol

    git co master  # needed for merging when in separate dir
    git pull       # get stuff done in the previous step
    git co gh-pages
    git co master doc/html
    rsync -avP doc/html/ .
    git rm -rf doc/
    # possibly manually add new files
    # git add -a
    git ci -a -m 'updated online docs'
    git push

Still requires check out of master to do a merge.
