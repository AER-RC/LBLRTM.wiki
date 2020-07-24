For the purposes of this documentation, the assumed LBLRTM release version is v12.10 (coming July 2020). The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/LBLRTM.git
git branch v12.10
git checkout v12.10
... (copy over modified files)
git commit -a -m 'code changes for LBLRTM v12.10'
git push origin v12.10
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/LBLRTM/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/LBLRTM.git
... (copy over modified files)
git commit -a -m 'code changes for LBLRTM v12.10'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/LBLRTM/releases). Tag and Release Title should be `v12.10`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/LBLRTM/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/LBLRTM/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/LBLRTM#cloning-the-latest-release-) section and anything else that might refer to previous release)

5. In repositories that are dependent on LBLRTM, point the LBLRTM submodule `HEAD` to the newest release:

```
git clone --recursive git@github.com:AER-RC/mt-ckd.git
cd LBLRTM
git checkout v12.10
```

6. GitHub package (Docker image, is the option for new packages not available anymore??)

7. Download Release/Tag into `/nas/project/rc_static/models/aer_lblrtm/` or model of interest

```
mkdir lblrtm_v12.10
cd lblrtm_v12.10
wget --output-document lblrtm_v12.10.tar.gz https://github.com/AER-RC/LBLRTM/archive/v12.10.tar.gz
tar xvf lblrtm_v12.10.tar.gz
mv LBLRTM-12.10/ lblrtm
```

8. pull release into local version (automated every Sunday evening)

```
cd /nas/project/rc/rc1/lblrtm_local_version
git pull
```

9. build local version (automated every Sunday evening)
