For the purposes of this documentation, the assumed LBLRTM release version is v12.10 (coming July 2020). The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/LBLRTM.git
cd LBLRTM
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
cd LBLRTM
... (copy over modified files)
git commit -a -m 'code changes for LBLRTM v12.10'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/LBLRTM/releases). Tag and Release Title should be `v12.10`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/LBLRTM/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/LBLRTM/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/LBLRTM#cloning-the-latest-release-) section and anything else that might refer to previous release)

5. In repositories that are dependent on LBLRTM, point the LBLRTM submodule `HEAD` to the newest release:

```
git clone --recursive git@github.com:AER-RC/MT_CKD.git
cd MT_CKD/LBLRTM
git checkout v12.10
git commit -a -m 'updated LBL to v12.10'
cd ..
git commit LBLRTM 'updated LBLRTM submodule'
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

The R&C group does **not** have write permissions to this directory or its subdirectories. This clone is **not** intended for development and is only available for reference and common builds of the models (see the next step). Currently, only @pernak18 has writer permissions in the directory, and a `cron` job automates the update every Sunday at midnight.

9. build local version (automated every Sunday evening)

Pre-built executable can be helpful to the R&C group so users can just use their paths on AER Linux servers rather than building their own. These are called the "local versions." This step is automated every Sunday at midnight, but to manually perform it:

```
/nas/ASR/rpernak/RC_releases/local_version_update/SVN_co_local.csh update >& /nas/ASR/rpernak/RC_releases/local_version_update/log_temp.txt
mv "/nas/ASR/rpernak/RC_releases/local_version_update/log_SVN_co_local_"`date -u +%Y``date -u +%m``date -u +%d`".txt" /nas/ASR/rpernak/RC_releases/local_version_update/local_version_update_logs
```

`pgf90` must be in the user path for these builds to work, since Linux executables are compiled with the PGI FORTRAN compiler.
