Basic protocol for preparing a release.

1. Raise issue for the release and tag with the milestone and the release tag. Discuss the release there.
1. Re-target issues to later releases if any issues are not completed.
1. Finalize [CHANGES](https://github.com/Becksteinlab/GromacsWrapper/blob/develop/CHANGES) (check release number and date); update AUTHORS etc if necessary.
1. Local checks
   * package builds and installs (using a virtual env)
     ```
     pip install --upgrade .
     ```

   * docs build 
     ```
     cd doc/sphinx && make html
     ```
   * run local tests (e.g., `nosetest -v`).
1. Merge into master
   ```
   git checkout master
   git merge develop
   ```

1. Set release to `True` in `gromacs/version.py` and commit. (Note: we use [semantic versioning](http://semver.org))
1. Tag as a release 
   ```
   git tag -m 'release MAJOR.MINOR.PATCH` release-MAJOR.MINOR.PATCH
   ```

1. Push master to GitHub
   ```
   git push
   git push --tags
   ```

1. Publish a release on GitHub (use the tag and add a short summary, using [CHANGES](https://github.com/Becksteinlab/GromacsWrapper/blob/develop/CHANGES) as a basis). 
   * tag: *release-MAJOR.MINOR.PATCH*
   * name: *release MAJOR.MINOR.PATCH*

1. Create the packages and upload to PyPi
   ```
   python setup.py sdist bdist_egg bdist_wheel upload
   ```

1. [[Preparing online docs|Create the docs]] and upload to PyPi
   ```
   source GMXRC
   python setup.py build_sphinx upload_docs
   ```
1. Increase the release number in develop (Note: we use [semantic versioning](http://semver.org))
   ```
   git checkout develop
   emacs gromacs/version.py
   git commit -m 'bumped release' gromacs/version.py
   git push
   ```

   (Increase the PATCH level of the release and make sure that `RELEASE = False`)
1. close the issue