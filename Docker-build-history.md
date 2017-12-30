From the project [README](https://github.com/jupyter/docker-stacks#stacks-tags-versioning-and-progress):

> Starting with git commit SHA 9bd33dcc8688:
> 
> * Every folder here on GitHub has an equivalent jupyter/<stack name> on Docker Hub.
> * The latest tag in each Docker Hub repository tracks the master branch HEAD reference on GitHub.
> * Any 12-character image tag on Docker Hub refers to a git commit SHA here on GitHub.
> * Users who want to know the contents of a specific tagged image on Docker Hub can take its tag and use it as a git SHA to inspect the state of this repo at the time of that image build.

|Date         |Docker tag / Git SHA                                                        |Commit message|
|-------------|----------------------------------------------------------------------------|--------------|
|Dec. 30, 2017|[2c80cf3537ca](https://github.com/jupyter/docker-stacks/commit/2c80cf3537ca)|Merge pull request #509 from tlinnet/master   Fix for granting SUDO to jovyan user and run bash commands.|
|Dec. 26, 2017|[0b3ec811c968](https://github.com/jupyter/docker-stacks/commit/0b3ec811c968)|Merge pull request #520 from codles/patch-2  Update Julia version in README to match script|
|Dec. 19, 2017|[db3ee82ad08a](https://github.com/jupyter/docker-stacks/commit/db3ee82ad08a)|Merge pull request #518 from ellisvalentiner/patch-1  Julia v0.6.2|
|Dec. 18, 2017|[e5c5a7d3e52d](https://github.com/jupyter/docker-stacks/commit/e5c5a7d3e52d)|Merge pull request #508 from parente/406-integration-tests  pytest integration tests|
|Dec. 04, 2017|[c7fb6660d096](https://github.com/jupyter/docker-stacks/commit/c7fb6660d096)|Merge pull request #510 from ellisvalentiner/julia-0.6.0  julia 0.6.0|
|Nov. 24, 2017|[033056e6d164](https://github.com/jupyter/docker-stacks/commit/033056e6d164)|Merge pull request #507 from tlinnet/master  Activate ipywidgets for JupyterLab. #505|
|Nov. 18, 2017|[e89b2fe9974b](https://github.com/jupyter/docker-stacks/commit/e89b2fe9974b)|Merge pull request #503 from fasib/fix-r-missing-tzdata  (fix) Add tzdata as R pre-requisites. #502|
|Nov. 14, 2017|[7fd175ec22c7](https://github.com/jupyter/docker-stacks/commit/7fd175ec22c7)|Merge pull request #499 from minrk/prepend-r-channel  prepend R channel|
|Nov. 14, 2017|[7fd175ec22c7](https://github.com/jupyter/docker-stacks/commit/7fd175ec22c7)|Merge pull request #499 from minrk/prepend-r-channel  prepend R channel|
|Nov. 13, 2017|[417e06bfc446](https://github.com/jupyter/docker-stacks/commit/417e06bfc446)|Merge pull request #496 from blacknred0/master  Patch R package install user issues|
|Nov. 11, 2017|[279b14bbdda3](https://github.com/jupyter/docker-stacks/commit/279b14bbdda3)|Merge pull request #495 from minrk/bump-miniconda  bump miniconda version to 4.3.30|
|Oct. 23, 2017|[da2c5a4d00fa](https://github.com/jupyter/docker-stacks/commit/da2c5a4d00fa)|Merge pull request #485 from tylere/master  Update jupyterlab to 0.28|
|Oct. 22, 2017|[9e9dea89d68c](https://github.com/jupyter/docker-stacks/commit/9e9dea89d68c)|Merge pull request #482 from gnestor/notebook-5.2.0  Upgrade to notebook 5.2.0|
|Sep. 29, 2017|[e1677043235c](https://github.com/jupyter/docker-stacks/commit/e1677043235c)|Merge pull request #473 from gnestor/master  Upgrade to notebook 5.1|
|Sep. 10, 2017|[ae885c0a6226](https://github.com/jupyter/docker-stacks/commit/ae885c0a6226)|Merge pull request #462 from parente/fix-facets  Fix facets install|
|Sep. 09, 2017|[3b04f14d3736](https://github.com/jupyter/docker-stacks/commit/3b04f14d3736)|Merge pull request #453 from naveenkumarmarri/master  Added support for facets visualization|
|Sep. 08, 2017|[7c45ec67c8e7](https://github.com/jupyter/docker-stacks/commit/7c45ec67c8e7)|Merge pull request #458 from minrk/fix-workdir  homedir fixes|
|Sep. 06, 2017|[c64b1e33ae52](https://github.com/jupyter/docker-stacks/commit/c64b1e33ae52)|Merge pull request #457 from ontouchstart/ontouchstart  Fix inherit-diagram: debian@SHA -> ubuntu@SHA|
|Sep. 05, 2017|[786611348de1](https://github.com/jupyter/docker-stacks/commit/786611348de1)|Merge pull request #456 from parente/add-keras-stack  Add keras|
|Sep. 04, 2017|[16e6d72cbff3](https://github.com/jupyter/docker-stacks/commit/16e6d72cbff3)|Merge pull request #452 from parente/bump-ipywidgets  Update ipywidgets to 7.0.x|
|Aug. 29, 2017|[cf6258237ff9](https://github.com/jupyter/docker-stacks/commit/cf6258237ff9)|Merge pull request #451 from parente/doc-fix-py2-ref  [ci skip] Remove py2 reference|
|Aug. 27, 2017|[c8797824e8c0](https://github.com/jupyter/docker-stacks/commit/c8797824e8c0)|Merge pull request #435 from minrk/permissions  use groups for managing write-access to files|
|Aug. 26, 2017|[93b880cb801c](https://github.com/jupyter/docker-stacks/commit/93b880cb801c)|Merge pull request #446 from parente/doc-ports-for-lab  [ci skip] Documentation improvements|
|Aug. 26, 2017|[93b880cb801c](https://github.com/jupyter/docker-stacks/commit/93b880cb801c)|Merge pull request #446 from parente/doc-ports-for-lab  [ci skip] Documentation improvements|
|Aug. 18, 2017|[8f56e3c47fec](https://github.com/jupyter/docker-stacks/commit/8f56e3c47fec)|Merge pull request #441 from jupyter/py2-readme  [ci skip] Note in README about Python 2.x|
|Aug. 16, 2017|[37af02395694](https://github.com/jupyter/docker-stacks/commit/37af02395694)|Merge pull request #438 from fouding/patch-2  fix condition-testing syntax bugs|
|Aug. 11, 2017|[5ded1de07260](https://github.com/jupyter/docker-stacks/commit/5ded1de07260)|Merge pull request #431 from minrk/docker-args  make jupyterhub env->cli args optional|
|Aug. 11, 2017|[cc9feab481f7](https://github.com/jupyter/docker-stacks/commit/cc9feab481f7)|Merge pull request #433 from minrk/rm-py2  Remove Python 2|
|Aug. 10, 2017|[82b978b3ceeb](https://github.com/jupyter/docker-stacks/commit/82b978b3ceeb)|Merge pull request #428 from minrk/ubu  proposal: base image on ubuntu:16.04 (LTS)|
|Aug. 10, 2017|[0c68990e9304](https://github.com/jupyter/docker-stacks/commit/0c68990e9304)|Merge pull request #425 from minrk/warn-ignored-config  warn about unused config|
|Aug. 09, 2017|[0c68990e9304](https://github.com/jupyter/docker-stacks/commit/0c68990e9304)|Merge pull request #425 from minrk/warn-ignored-config  warn about unused config|
|Jul. 21, 2017|[b4dd11e16ae4](https://github.com/jupyter/docker-stacks/commit/b4dd11e16ae4)|Merge pull request #420 from minrk/fix-check-root  start.sh: fix check for if we are root|
|Jul. 20, 2017|[608d828c25a0](https://github.com/jupyter/docker-stacks/commit/608d828c25a0)|Merge pull request #417 from uodna/upgrade-spark-2.2.0  Upgrade Spark to 2.2.0|
|Jul. 11, 2017|[c1b0cf6bf4d6](https://github.com/jupyter/docker-stacks/commit/c1b0cf6bf4d6)|Merge pull request #413 from parente/docker-cloud  Enable master branch build-tag-push on Docker Cloud|
|Jul. 11, 2017|[c1b0cf6bf4d6](https://github.com/jupyter/docker-stacks/commit/c1b0cf6bf4d6)|Merge pull request #413 from parente/docker-cloud  Enable master branch build-tag-push on Docker Cloud|
|Jun. 29, 2017|[8e15d329f1e9](https://github.com/jupyter/docker-stacks/commit/8e15d329f1e9)|Merge pull request #407 from parente/miniconda-py36-spy  miniconda 4.3.x, python 3.6, spylon 0.4, sparklyr|
|Jun. 25, 2017|[628fbcb24afd](https://github.com/jupyter/docker-stacks/commit/628fbcb24afd)|Merge pull request #404 from pando85/master  [Update] Spark updated to 2.1.1|
|Jun. 21, 2017|[d7b570a16da5](https://github.com/jupyter/docker-stacks/commit/d7b570a16da5)|Merge pull request #403 from parente/fix-includedir  Revert "Fix sudoers.d inclusion on debian img (fix #394)"|
|Jun. 10, 2017|[df7a34bebed0](https://github.com/jupyter/docker-stacks/commit/df7a34bebed0)|Merge pull request #397 from Stibbons/start_logs_pr  Add logs to start.sh|
|May. 27, 2017|[11be019e4079](https://github.com/jupyter/docker-stacks/commit/11be019e4079)|Merge pull request #387 from stolho/master  Change GID of NB_USER to NB_GID if NB_GID is passed as a parameter|
|May. 16, 2017|[bb222f49222e](https://github.com/jupyter/docker-stacks/commit/bb222f49222e)|Merge pull request #375 from minrk/system-wide  reduce files in home directory a bit|
|May. 13, 2017|[cfddc5a3163f](https://github.com/jupyter/docker-stacks/commit/cfddc5a3163f)|Merge pull request #380 from jbn/master  Add fonts-liberation requirement, fix #372|
|May. 01, 2017|[599db13f9123](https://github.com/jupyter/docker-stacks/commit/599db13f9123)|Merge pull request #374 from naveenkumarmarri/master  changes for accomomdating lmodern|
|Apr. 30, 2017|[ef9ef707038d](https://github.com/jupyter/docker-stacks/commit/ef9ef707038d)|Merge pull request #373 from naveenkumarmarri/master  PR for issue #367|
|Apr. 06, 2017|[eb70bcf1a292](https://github.com/jupyter/docker-stacks/commit/eb70bcf1a292)|Merge pull request #366 from parente/update-notebook-5.0  Bump to notebook 5.0, jupyterlab 0.18|
|Mar. 17, 2017|[c33a7dc0eece](https://github.com/jupyter/docker-stacks/commit/c33a7dc0eece)|Merge pull request #355 from minrk/jupyterlab  add jupyterlab 0.17 to minimal-notebook|
|Mar. 16, 2017|[9e056d61b7a5](https://github.com/jupyter/docker-stacks/commit/9e056d61b7a5)|Merge pull request #354 from dleehr/master  Adds texlive-xetex package|
|Mar. 15, 2017|[6383877f1242](https://github.com/jupyter/docker-stacks/commit/6383877f1242)|Merge pull request #352 from rudolfkral/patch-1  Bump Py4J to 0.10.4|
|Mar. 14, 2017|[07292b8ebdd5](https://github.com/jupyter/docker-stacks/commit/07292b8ebdd5)|Merge pull request #350 from basnijholt/master  Bump all the package versions|
|Mar. 05, 2017|[72cca2a7f3ea](https://github.com/jupyter/docker-stacks/commit/72cca2a7f3ea)|Merge pull request #347 from jupyter/fix-342-newer-jessie  Fix #342: Update debian:jessie base image|
|Mar. 04, 2017|[72cca2a7f3ea](https://github.com/jupyter/docker-stacks/commit/72cca2a7f3ea)|Merge pull request #347 from jupyter/fix-342-newer-jessie  Fix #342: Update debian:jessie base image|
|Feb. 20, 2017|[387f29b6ca83](https://github.com/jupyter/docker-stacks/commit/387f29b6ca83)|Merge pull request #344 from ramhiser/add-r-tidyverse  R's tidyverse added to r-notebook and datascience-notebook|
|Jan. 20, 2017|[228ae7a44e0c](https://github.com/jupyter/docker-stacks/commit/228ae7a44e0c)|Merge pull request #329 from jvalhondo/patch-1  update scikit-learn to latest release (v0.18*)|
|Jan. 12, 2017|[fa77fe99579b](https://github.com/jupyter/docker-stacks/commit/fa77fe99579b)|Merge pull request #324 from parente/r-3.3.2  Upgrade to r-base 3.3.2|
|Jan. 10, 2017|[0ceed123a40b](https://github.com/jupyter/docker-stacks/commit/0ceed123a40b)|Merge pull request #328 from mariusvniekerk/spylon-kernel  Pin spylon-kernel version|
|Jan. 02, 2017|[6018daa19365](https://github.com/jupyter/docker-stacks/commit/6018daa19365)|Merge pull request #322 from parente/base-image-updates  debian, miniconda, notebook version, option updates|
|Dec. 31, 2016|[b17be6205231](https://github.com/jupyter/docker-stacks/commit/b17be6205231)|Merge pull request #320 from parente/fix-315-toree-sys-prefix  Install Toree to conda env instead of user home|
|Dec. 10, 2016|[6399d2faf16f](https://github.com/jupyter/docker-stacks/commit/6399d2faf16f)|Merge pull request #312 from skumagai/tf-0.11.0  TensorFlow 0.11.0|
|Dec. 10, 2016|[2410ad57203a](https://github.com/jupyter/docker-stacks/commit/2410ad57203a)|Merge pull request #263 from parente/upgrade-spark-2.0  Upgrade Spark to 2.0.2|
|Dec. 06, 2016|[18e5563b7486](https://github.com/jupyter/docker-stacks/commit/18e5563b7486)|Merge pull request #310 from minrk/hub-7  JupyterHub 0.7|
|Nov. 30, 2016|[bde52ed89463](https://github.com/jupyter/docker-stacks/commit/bde52ed89463)|Merge pull request #307 from slarson/master  Add vincent, beautifulsoup, and xlrd to scipy-notebook|
|Nov. 18, 2016|[c411f52fcc93](https://github.com/jupyter/docker-stacks/commit/c411f52fcc93)|Merge pull request #302 from alanhdu/master  Update Julia version to 0.5|
|Oct. 22, 2016|[6939ea1b1df3](https://github.com/jupyter/docker-stacks/commit/6939ea1b1df3)|Merge pull request #296 from parente/fix-mkl-openblas-mixing  Don't mix mkl and open_blas packages|
|Oct. 13, 2016|[23dbbebddc3d](https://github.com/jupyter/docker-stacks/commit/23dbbebddc3d)|Merge pull request #291 from ljishen/master  Update pandas to version 0.19*|
|Oct. 12, 2016|[1c812e5e06ab](https://github.com/jupyter/docker-stacks/commit/1c812e5e06ab)|Merge pull request #294 from parente/fix-nbuid-regression  Fix #269, NB_UID regression|
|Sep. 28, 2016|[28515ed64e5e](https://github.com/jupyter/docker-stacks/commit/28515ed64e5e)|Merge pull request #290 from minrk/cdn  use cdn for apt|
|Sep. 22, 2016|[d0b2d159cc6c](https://github.com/jupyter/docker-stacks/commit/d0b2d159cc6c)|Merge pull request #286 from parente/update-ipywidgets  Update ipywidgets to 5.2|
|Sep. 14, 2016|[54552d36cf0a](https://github.com/jupyter/docker-stacks/commit/54552d36cf0a)|Merge pull request #278 from parente/fix-r-plotting-again  Workaround for R plotting regression|
|Sep. 09, 2016|[749017d878d6](https://github.com/jupyter/docker-stacks/commit/749017d878d6)|Merge pull request #275 from okoethibm/master  avoid creation of intermediate shell in start-notebook.sh|
|Aug. 26, 2016|[98f275e5347e](https://github.com/jupyter/docker-stacks/commit/98f275e5347e)|Merge pull request #266 from waitingkuo/tensorflow  Add jupyter/tensorflow-notebook image|
|Aug. 14, 2016|[8ee3ea7a590a](https://github.com/jupyter/docker-stacks/commit/8ee3ea7a590a)|Merge pull request #260 from jakirkham/update_tini  Update `tini` to `v0.10.0`|
|Aug. 12, 2016|[69a5c1ab7ff7](https://github.com/jupyter/docker-stacks/commit/69a5c1ab7ff7)|Merge pull request #258 from parente/generic-start  Add a generic start.sh script to images|
|Aug. 12, 2016|[7001472997fa](https://github.com/jupyter/docker-stacks/commit/7001472997fa)|Merge pull request #259 from tylere/master  Upgrade hdf5 and h5py conda packages|
|Aug. 10, 2016|[54838ed4acb1](https://github.com/jupyter/docker-stacks/commit/54838ed4acb1)|Merge pull request #257 from jakirkham/disable_conda_auto_update  Disable `conda` auto-update|
|Aug. 09, 2016|[05ccd6db25ea](https://github.com/jupyter/docker-stacks/commit/05ccd6db25ea)|Merge pull request #253 from parente/miniconda-update  Update conda to 4.1.11 in base-notebook|
|Jul. 28, 2016|[1d374670daaa](https://github.com/jupyter/docker-stacks/commit/1d374670daaa)|Merge pull request #249 from midnightradio/master  add sqlalchemy to conda install command|
|Jul. 27, 2016|[07a7c4d6d447](https://github.com/jupyter/docker-stacks/commit/07a7c4d6d447)|Merge pull request #246 from parente/add-inkscape  Add inkscape to fix SVGs in PDFs|
|Jul. 15, 2016|[97a5071c5775](https://github.com/jupyter/docker-stacks/commit/97a5071c5775)|Merge pull request #238 from poplav/bump_r_version  Update R version to 3.3* in r-notebook and datascience-notebook|
|Jul. 13, 2016|[3aa2f70cb868](https://github.com/jupyter/docker-stacks/commit/3aa2f70cb868)|Merge pull request #237 from poplav/bump_r_version  Update R version to 3.3*|
|Jul. 13, 2016|[2485724a08c9](https://github.com/jupyter/docker-stacks/commit/2485724a08c9)|Merge pull request #236 from parente/mpl-inline  Default matplotlib to inline backend|
|Jul. 07, 2016|[9f67ac2ec481](https://github.com/jupyter/docker-stacks/commit/9f67ac2ec481)|Merge pull request #233 from poplav/bump_pandas_version  Update pandas version to 0.18*|
|Jun. 29, 2016|[e736784a1a8f](https://github.com/jupyter/docker-stacks/commit/e736784a1a8f)|Merge pull request #226 from minrk/scipy-pyspark  inherit pyspark from scipy-notebook|
|Jun. 28, 2016|[dd0b2ed864e0](https://github.com/jupyter/docker-stacks/commit/dd0b2ed864e0)|Merge pull request #227 from minrk/only-mv-julia  Only move julia kernelspec|
|Jun. 28, 2016|[9f5bbec91d6a](https://github.com/jupyter/docker-stacks/commit/9f5bbec91d6a)|Merge pull request #223 from leosartaj/sympy  update sympy to 1.0|
|May. 31, 2016|[a249876881d3](https://github.com/jupyter/docker-stacks/commit/a249876881d3)|Merge pull request #217 from parente/various-tuneups  Various tuneups|
|May. 27, 2016|[8015c88c4b11](https://github.com/jupyter/docker-stacks/commit/8015c88c4b11)|Fix missing execute bit  Time for a rebuild!|
|May. 27, 2016|[f3028232e94a](https://github.com/jupyter/docker-stacks/commit/f3028232e94a)|Merge pull request #209 from parente/tiny-notebook Base notebook stack
|May. 16, 2016|[dc6ae8bd8209](https://github.com/jupyter/docker-stacks/commit/dc6ae8bd8209)|Merge pull request #208 from parente/bump-debian-cves  Update debian base image for CVEs|
|May. 11, 2016|[401575ede910](https://github.com/jupyter/docker-stacks/commit/401575ede910)|Merge pull request #204 from lbustelo/UpgradeToree0.1.0.dev5  Bump Spark to 1.6.1, Toree to 0.1.0.dev7|
|May. 05, 2016|[2bcf753a6695](https://github.com/jupyter/docker-stacks/commit/2bcf753a6695)|Merge pull request #192 from parente/notebook-4.2  [WIP] Upgrade to notebook 4.2, ipywidgets 5.0|
|Apr. 13, 2016|[2d878db5cbff](https://github.com/jupyter/docker-stacks/commit/2d878db5cbff)|Merge pull request #185 from jtyberg/single-user  Add single-user scripts to minimal-notebook.|
|Apr. 11, 2016|[0cb52a070a6b](https://github.com/jupyter/docker-stacks/commit/0cb52a070a6b)|Merge pull request #179 from parente/add-numexpr  Add numexpr to wherever pandas is|
|Mar. 22, 2016|[9f4ed032bada](https://github.com/jupyter/docker-stacks/commit/9f4ed032bada)|Merge pull request #166 from mkolovic/add-hdf5-julia  Add hdf5 julia support to datascience stack|
|Mar. 21, 2016|[258e25c03cba](https://github.com/jupyter/docker-stacks/commit/258e25c03cba)|Merge pull request #162 from minrk/singleuser  build JupyterHub singleuser images for each notebook stack|
|Mar. 18, 2016|[8dfd60b729bf](https://github.com/jupyter/docker-stacks/commit/8dfd60b729bf)|Merge pull request #163 from parente/unify-pyspark-all-spark  Rebase all-spark-notebook on pyspark-notebook|
|Mar. 18, 2016|[d9c84303423e](https://github.com/jupyter/docker-stacks/commit/d9c84303423e)|Merge pull request #158 from mcapuccini/all-spark-notebook/upgrade-mesos  Switch to Mesos Jessie repository, and upgrade to 0.25|
|Mar. 14, 2016|[918deae45315](https://github.com/jupyter/docker-stacks/commit/918deae45315)|Merge pull request #155 from parente/rebase-datascience-notebook  Rebase datascience-notebook on scipy-notebook|
|Mar. 14, 2016|[2c7802b5583c](https://github.com/jupyter/docker-stacks/commit/2c7802b5583c)|Merge pull request #149 from jakirkham/r_channel_squash  Add and install from the r channel with conda|
|Mar. 08, 2016|[457c3edf4b0a](https://github.com/jupyter/docker-stacks/commit/457c3edf4b0a)|Merge pull request #144 from lbustelo/master  Modified to install Apache Toree using pip|
|Mar. 08, 2016|[0abf8cdf0ad0](https://github.com/jupyter/docker-stacks/commit/0abf8cdf0ad0)|Merge pull request #148 from jakirkham/clean_apt_list  Clean apt-get list|
|Mar. 07, 2016|[0cddf3ec4afa](https://github.com/jupyter/docker-stacks/commit/0cddf3ec4afa)|Merge pull request #134 from jakirkham/use_travis_ci  Use Travis CI|
|Mar. 06, 2016|[58ce0411f202](https://github.com/jupyter/docker-stacks/commit/58ce0411f202)|Merge pull request #133 from jakirkham/clean_conda  Clean conda|
|Mar. 04, 2016|[c9428336463c](https://github.com/jupyter/docker-stacks/commit/c9428336463c)|Merge pull request #128 from parente/add-libav  Add libav-tools for matplotlib animation|
|Feb. 26, 2016|[c9428336463c](https://github.com/jupyter/docker-stacks/commit/c9428336463c)|Merge pull request #128 from parente/add-libav  Add libav-tools for matplotlib animation|
|Feb. 13, 2016|[9f9907cf1df8](https://github.com/jupyter/docker-stacks/commit/9f9907cf1df8)|Merge pull request #122 from parente/update-py35-h5py  Bump python libs to match other images|
|Feb. 04, 2016|[8021f892543c](https://github.com/jupyter/docker-stacks/commit/8021f892543c)|Merge pull request #117 from parente/fix-py4j-path  Fix py4j version and path|
|Feb. 03, 2016|[5027228b6a76](https://github.com/jupyter/docker-stacks/commit/5027228b6a76)|Merge pull request #115 from parente/spark-1.6.0-toree  Bump to Spark 1.6.0 with Apache Toree|
|Feb. 03, 2016|[55d5ca6be183](https://github.com/jupyter/docker-stacks/commit/55d5ca6be183)|Merge pull request #112 from parente/fix-python2-path  Set PYSPARK_PYTHON path in python2 kernelspec|
|Jan. 25, 2016|[0017b56d93c9](https://github.com/jupyter/docker-stacks/commit/0017b56d93c9)|Merge pull request #107 from parente/bump-min-kern  Bump kernel gateway to 0.3.1|
|Jan. 21, 2016|[761010eda90d](https://github.com/jupyter/docker-stacks/commit/761010eda90d)|Merge pull request #104 from parente/notebook-4.1  Notebook 4.1.x|
|Jan. 14, 2016|[9cb6443840b2](https://github.com/jupyter/docker-stacks/commit/9cb6443840b2)|Merge pull request #102 from parente/more-minimal-kernel  Remove build deps from minimal-kernel image|
|Jan. 12, 2016|[e7c2515ad9b2](https://github.com/jupyter/docker-stacks/commit/e7c2515ad9b2)|Include minimal-kernel stack in build process|
|Jan. 08, 2016|[c922d1f83e0b](https://github.com/jupyter/docker-stacks/commit/c922d1f83e0b)|Merge pull request #101 from parente/fix-pdf  Add texlive-generic-recommended to fix PDF export|
|Jan. 04, 2016|[2988869079e6](https://github.com/jupyter/docker-stacks/commit/2988869079e6)|Merge pull request #92 from parente/jovyan-by-default  Make jovyan the default user for the docker cmd|
|Jan. 02, 2016|[092fe70190dc](https://github.com/jupyter/docker-stacks/commit/092fe70190dc)|Merge pull request #93 from parente/add-libxrender1  Install libxrender1 to appease matplotlib et al.|
|Dec. 17, 2015|[2d125a7161b5](https://github.com/jupyter/docker-stacks/commit/2d125a7161b5)|Merge pull request #88 from parente/fix-r-zmq  Bump r-irkernel to 0.5 to fix zmq issue|
|Dec. 09, 2015|[3afdf219f078](https://github.com/jupyter/docker-stacks/commit/3afdf219f078)|Merge pull request #77 from lbustelo/master  Updating to reflect changes in how Spark Kernel is build and packaged|
|Dec. 07, 2015|[cbf05e05fca9](https://github.com/jupyter/docker-stacks/commit/cbf05e05fca9)|Merge pull request #74 from parente/add-rpy2  Add rpy2|
|Dec. 04, 2015|[a5678f472c25](https://github.com/jupyter/docker-stacks/commit/a5678f472c25)|Merge pull request #72 from parente/fix-ds-bump  Fix datascience-notebook build after pandas bump|
|Nov. 19, 2015|[dbb9c7b50531](https://github.com/jupyter/docker-stacks/commit/dbb9c7b50531)|Merge pull request #66 from parente/pin-spark-kernel  Build spark kernel from specific SHA|
|Oct. 24, 2015|[a388c4a66fd4](https://github.com/jupyter/docker-stacks/commit/a388c4a66fd4)|Add temporary rzmq workaround to other R stacks  Required to rebuild now that a merge went in touching minimal|
|Oct. 23, 2015|[1fb0494a3be9](https://github.com/jupyter/docker-stacks/commit/1fb0494a3be9)|Merge pull request #57 from parente/fix-r-deps-in-all-spark  Add system prereqs for R to all-spark-notebook|
|Oct. 22, 2015|[945db0f8fd41](https://github.com/jupyter/docker-stacks/commit/945db0f8fd41)|Merge pull request #56 from parente/spark-1.5.1  Update to Spark 1.5.1|
|Oct. 16, 2015|[9bd33dcc8688](https://github.com/jupyter/docker-stacks/commit/9bd33dcc8688)|Fix release-all build ordering  It was working, but it could end up using an old minimal notebook to rebuild other stacks before rebuilding minimal-notebook|