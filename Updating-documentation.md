These instructions show how to update the documentation at https://usgs.github.io/eaarl-py when a new release is made.

Clone the repository and build the documentation.
```
git clone git@github.com:usgs/eaarl-py.git
cd eaarl-py/docs
make html
cd ../..
```

Clone a new copy of the repository and check out the gh-pages branch.
```
git clone git@github.com:usgs/eaarl-py.git doc
cd doc
git checkout -t origin/gh-pages
```

Replace the documentation with the copy you just built.
```
rm -rf *
rsync -ar ../eaarl-py/docs/_build/html/ ./
```

Perform a sanity check to make sure it looks reasonable.
```
git status
```

Commit the new documentation and push it to deploy. (Replace 1.x.x with the current version number.)
```
git add .
git commit -m 'Documentation for 1.x.x.'
git push origin gh-pages
```