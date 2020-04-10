* i thought the `run_examples` were taking up too much disk space for a code repository, but it turns out that the tags were the majority of the repository space. Without `run_examples` or tags:

```
% git clone git@lex-gitlab.aer.com:RC/LBLRTM2.git
Cloning into 'LBLRTM2'...
% cd LBLRTM2/
% ls
build docs  src
% du -hs
 16M	.
```

that's acceptable, probably. with tags:

```
% ls
build docs  src
% du -hs
458M	.
% du -hs */
 36K	build/
4.8M	docs/
5.3M	src/
% du -hs .git/
448M	.git/
```

note I was testing this with AER's Gitlab server, which I wanted to do before pushing to GitHub.

* mm....`run_examples` are still pretty big:

```
% svn2git https://svn.aer.com/svn/aer/project/RD/LBLRTM/ --authors authors-lblrtm.txt --no-minimize-url
% du -hs */ .git
40K	build/
4.9M	docs/
157M	run_examples/
5.3M	src/
542M	.git
```

* just to be safe, i saved the `ABSCO` tag as a release and a branch (locally):

```
% git remote -v
origin	git@github.com:AER-RC/LBLRTM.git (fetch)
origin	git@github.com:AER-RC/LBLRTM.git (push)
% pwd
/Users/rpernak/Work/LBLRTM
% git branch ABSCO
% git checkout ABSCO
Switched to branch 'ABSCO'
% git push -u origin ABSCO
```

* i've removed the `docs/FAQ_LBLRTM.doc` from version control. we can still edit that locally (think: local version), then upload the PDF, which shows up nicely in the web interface. this will suffice into i convert everything to Markdown

```
 2121  git filter-branch --tree-filter "rm FAQ_LBLRTM.doc" --prune-empty HEAD
 2123  git rm docs/FAQ_LBLRTM.doc 
 2127  git for-each-ref --format="%(refname)" refs/original/ | xargs -n 1 git update-ref -d
 2131  echo "*.doc" >> .gitignore 
 2135  git commit -a -m 'removed FAQ MS Word doc from history'
 2136  git gc
 2137  git push origin master --force
```

* my intention was actually not to push the tags to GitHub, anyway. with RRTMG, we are only posting releases starting with the first GitHub release, and i plan to do the same with LBLRTM and other RC models. this approach looks like it'll save some space. because of this plan, i did not include tags or branches in the migration:

```
% cat authors-lblrtm.txt 
 =  <>
bobk = bobk <bobk>
cadyp = cadyp <cadyp>
clough = clough <clough>
dgombos = dgombos <dgombos>
dweisens = dweisens <dweisens>
gallery = gallery <gallery>
jdelamer = jdelamer <jdelamer>
kcadyper = kcadyper <kcadyper>
malvarad = malvarad <malvarad>
miacono = miacono <miacono>
mshep = mshep <mshep>
patbrown = patbrown <patbrown>
pbrown = pbrown <pbrown>
rpernak = rpernak <rpernak>
vpayne = vpayne <vpayne>
(no author) = no_author <no_author@no_author>

% cat .gitignore 
run_examples

% svn2git https://svn.aer.com/svn/aer/project/RD/LBLRTM/trunk --authors authors-lblrtm.txt --no-minimize-url
% git filter-branch --tree-filter "rm -rf run_examples" --prune-empty HEAD
% git for-each-ref --format="%(refname)" refs/original/ | xargs -n 1 git update-ref -d
% git gc
% foreach TAG ( `git tag` )
foreach> git tag -d $TAG
foreach> end
% git push --all origin
% git push --tags origin
```

* `run_examples` are currently not available but will be eventually, perhaps in the form of a Jupyter Notebook to help end users with running the model

* [removing directories from history](https://stackoverflow.com/questions/10067848/remove-folder-and-its-contents-from-git-githubs-history)

* first migrated [aer_rt_utils](https://github.com/AER-RC/aer_rt_utils) to GitHub, then added as a submodule (see `README.md`. then pushed LBLRTM from AER Gitlab to GitHub.
  * this required a `--force` because the ABSCO release had its own `aer_rt_utils` and included the `FAQ_LBLRTM.doc` i removed
  * to checkout the ABSCO branch or release, one has to `rm -rf aer_rt_utils`, then `git checkout absco` or `git checkout tags/absco`, respectively. this is because `aer_rt_utils` was not a submodule with this release