For internal development, we wanted a private repository. GitHub doesn't allow accessibility levels to change between branches **or** forks, so to have something completely private, I've mirrored this repository as of commit 96bd498d881f32b5c64d50c65d5cc13ef21c854f to AER's internal Gitlab server `lex-gitlab` with:

```
% pwd
/rd47/scratch/RC/LBLRTM
% git remote -v
origin	git@github.com:AER-RC/LBLRTM.git (fetch)
origin	git@github.com:AER-RC/LBLRTM.git (push)
% git remote add mirror git@lex-gitlab.aer.com:RC/lblrtm.git
% git push -u mirror --all
% git push -u mirror --tags
```

note: i have not used the [Gitlab-recommended](https://docs.gitlab.com/ee/user/project/repository/mirror/) (and much simpler) web interface to mirror. i was not successful with that initially.