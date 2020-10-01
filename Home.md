# The Li-Pro.Net Sphinx Primer FAQ

## How to merge my own PR manually?

If not done clone the repository with `git clone git@github.com:lipro/lpn-doc-sphinx-primer.git`.

**Step 1:** From my project repository, check out a new branch and test the changes.
```
cd lpn-doc-sphinx-primer
git checkout -b rexut-master master
git pull https://github.com/rexut/lpn-doc-sphinx-primer.git master
```
Now make tests with this branch.

**Step 2:** Merge the changes and fix references to status badges.
```
git checkout master
git merge --no-ff --no-commit --signoff rexut-master
gvim README.md
git diff
```
> ```
> diff --git a/README.md b/README.md
> index 100388c..b5822e6 100644
> --- a/README.md
> +++ b/README.md
> @@ -1,5 +1,5 @@
> -[![Documentation Status](https://readthedocs.org/projects/lpn-doc-sphinx-primer-devel/badge/?version=latest)](https://lpn-doc-sphinx-> primer-devel.readthedocs.io/)
> -[![Build Status](https://travis-ci.org/rexut/lpn-doc-sphinx-primer.svg?branch=master)](https://travis-ci.org/rexut/lpn-doc-sphinx-primer)
> +[![Documentation Status](https://readthedocs.org/projects/lpn-doc-sphinx-primer/badge/?version=latest)](https://lpn-doc-sphinx-primer.readthedocs.io/en/latest/)
> +[![Build Status](https://travis-ci.org/lipro/lpn-doc-sphinx-primer.svg?branch=master)](https://travis-ci.org/lipro/lpn-doc-sphinx-primer)
>  
>  # Li-Pro.Net Sphinx Primer
>  
> ```
```
git add README.md
git commit --signoff --edit
```
> ```
> Merge branch 'rexut-master'
> 
> pull request #5
> 
> Extended content in the chapter "Extensions"
> 
> Signed-off-by: Stephan Linz <linz@li-pro.net>
> ```

**Step 3:** Update on GitHub.
```
git push origin master
```

## How to release a new version?

If not done clone the repository with `git clone git@github.com:lipro/lpn-doc-sphinx-primer.git`.

**Step 1:** Create new entry in the "Document Revisions" table.
```
cd lpn-doc-sphinx-primer
gvim source/docverslog.rsti
git diff
```
> ```
> diff --git a/source/docverslog.rsti b/source/docverslog.rsti
> index 68ec8b4..8d5be10 100644
> --- a/source/docverslog.rsti
> +++ b/source/docverslog.rsti
> @@ -10,6 +10,7 @@
>     :widths: 10, 50, 20, 20
>     :stub-columns: 1
>  
> +   '0.0.5', 'extended content in chapter "Extensions", template finetuning, extend local extension', '|slz|', '2020-10-01'
>     '0.0.4', 'initial content in chapters "Concepts"', '|slz|', '2020-09-14'
>     '0.0.3', 'initial content in chapters "Extensions"', '|slz|', '2020-09-11'
>     '0.0.2', 'initial content in chapters "Cheat Sheet" and "Themes"', '|slz|', '2020-09-08'
> ```
```
git add source/docverslog.rsti
git commit --signoff --message='Bump to version 0.0.5'
```

**Step 2:** Create new version tag.
```
git tag --sign --message='v0.0.5' 0.0.5
```

**Step 4:** Update on GitHub.
```
git push --tags origin master
```