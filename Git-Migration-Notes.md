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
```

* `run_examples` are currently not available but will be eventually, perhaps in the form of a Jupyter Notebook to help end users with running the model

* [removing directories from history](https://stackoverflow.com/questions/10067848/remove-folder-and-its-contents-from-git-githubs-history)