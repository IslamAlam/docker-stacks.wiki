# Build manifest for image: datascience-notebook:9cdc6051074b

## Build Info

* Build datetime: 2022-02-04T15:21:15Z
* Docker image: jupyter/datascience-notebook:9cdc6051074b
* Docker image size: 4.56GB
* Git commit SHA: [9cdc6051074b92c7d11f6d30566541311edb5093](https://github.com/jupyter/docker-stacks/commit/9cdc6051074b92c7d11f6d30566541311edb5093)
* Git commit message:
```
Merge pull request #1601 from mathbunnyru/asalikhov/cleanup_minimal_system_packages

Only install system packages which are useful for many people
```

## Python Packages

```
Python 3.9.7
```

```

                  __    __    __    __
                 /  \  /  \  /  \  /  \
                /    \/    \/    \/    \
███████████████/  /██/  /██/  /██/  /████████████████████████
              /  / \   / \   / \   / \  \____
             /  /   \_/   \_/   \_/   \    o \__,
            / _/                       \_____/  `
            |/
        ███╗   ███╗ █████╗ ███╗   ███╗██████╗  █████╗
        ████╗ ████║██╔══██╗████╗ ████║██╔══██╗██╔══██╗
        ██╔████╔██║███████║██╔████╔██║██████╔╝███████║
        ██║╚██╔╝██║██╔══██║██║╚██╔╝██║██╔══██╗██╔══██║
        ██║ ╚═╝ ██║██║  ██║██║ ╚═╝ ██║██████╔╝██║  ██║
        ╚═╝     ╚═╝╚═╝  ╚═╝╚═╝     ╚═╝╚═════╝ ╚═╝  ╚═╝

        mamba (0.20.0) supported by @QuantStack

        GitHub:  https://github.com/mamba-org/mamba
        Twitter: https://twitter.com/QuantStack

█████████████████████████████████████████████████████████████


     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 4.11.0
    conda-build version : not installed
         python version : 3.9.7.final.0
       virtual packages : __linux=5.11.0=0
                          __glibc=2.31=0
                          __unix=0=0
                          __archspec=1=x86_64
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
               platform : linux-64
             user-agent : conda/4.11.0 requests/2.27.1 CPython/3.9.7 Linux/5.11.0-1028-azure ubuntu/20.04.3 glibc/2.31
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

```
# packages in environment at /opt/conda:
#
# Name                    Version                   Build  Channel
_libgcc_mutex             0.1                 conda_forge    conda-forge
_openmp_mutex             4.5                      1_llvm    conda-forge
_r-mutex                  1.0.1               anacondar_1    conda-forge
alembic                   1.7.6              pyhd8ed1ab_0    conda-forge
altair                    4.2.0              pyhd8ed1ab_1    conda-forge
anyio                     3.5.0            py39hf3d152e_0    conda-forge
argon2-cffi               21.3.0             pyhd8ed1ab_0    conda-forge
argon2-cffi-bindings      21.2.0           py39h3811e60_1    conda-forge
asttokens                 2.0.5              pyhd8ed1ab_0    conda-forge
async_generator           1.10                       py_0    conda-forge
attrs                     21.4.0             pyhd8ed1ab_0    conda-forge
babel                     2.9.1              pyh44b312d_0    conda-forge
backcall                  0.2.0              pyh9f0ad1d_0    conda-forge
backports                 1.0                        py_2    conda-forge
backports.functools_lru_cache 1.6.4              pyhd8ed1ab_0    conda-forge
beautifulsoup4            4.10.0             pyha770c72_0    conda-forge
binutils_impl_linux-64    2.36.1               h193b22a_2    conda-forge
binutils_linux-64         2.36                 hf3e587d_4    conda-forge
black                     22.1.0             pyhd8ed1ab_0    conda-forge
blas                      2.113                  openblas    conda-forge
blas-devel                3.9.0           13_linux64_openblas    conda-forge
bleach                    4.1.0              pyhd8ed1ab_0    conda-forge
blinker                   1.4                        py_1    conda-forge
blosc                     1.21.0               h9c3ff4c_0    conda-forge
bokeh                     2.4.2            py39hf3d152e_0    conda-forge
bottleneck                1.3.2            py39hce5d2b2_5    conda-forge
brotli                    1.0.9                h7f98852_6    conda-forge
brotli-bin                1.0.9                h7f98852_6    conda-forge
brotlipy                  0.7.0           py39h3811e60_1003    conda-forge
brunsli                   0.1                  h9c3ff4c_0    conda-forge
bwidget                   1.9.14               ha770c72_1    conda-forge
bzip2                     1.0.8                h7f98852_4    conda-forge
c-ares                    1.18.1               h7f98852_0    conda-forge
c-blosc2                  2.0.4                h5f21a17_1    conda-forge
ca-certificates           2021.10.8            ha878542_0    conda-forge
cached-property           1.5.2                hd8ed1ab_1    conda-forge
cached_property           1.5.2              pyha770c72_1    conda-forge
cairo                     1.16.0            ha00ac49_1009    conda-forge
certifi                   2021.10.8        py39hf3d152e_1    conda-forge
certipy                   0.1.3                      py_0    conda-forge
cffi                      1.15.0           py39h4bc2ebd_0    conda-forge
cfitsio                   4.0.0                h9a35b8e_0    conda-forge
charls                    2.2.0                h9c3ff4c_0    conda-forge
charset-normalizer        2.0.11             pyhd8ed1ab_0    conda-forge
click                     8.0.3            py39hf3d152e_1    conda-forge
cloudpickle               2.0.0              pyhd8ed1ab_0    conda-forge
colorama                  0.4.4              pyh9f0ad1d_0    conda-forge
conda                     4.11.0           py39hf3d152e_0    conda-forge
conda-package-handling    1.7.3            py39h3811e60_1    conda-forge
configurable-http-proxy   4.5.1           node14_h5556789_0    conda-forge
cryptography              36.0.1           py39h95dcef6_0    conda-forge
curl                      7.81.0               h2574ce0_0    conda-forge
cycler                    0.11.0             pyhd8ed1ab_0    conda-forge
cython                    0.29.27          py39he80948d_0    conda-forge
cytoolz                   0.11.2           py39h3811e60_1    conda-forge
dask                      2022.1.1           pyhd8ed1ab_0    conda-forge
dask-core                 2022.1.1           pyhd8ed1ab_0    conda-forge
dataclasses               0.8                pyhc8e2a94_3    conda-forge
debugpy                   1.5.1            py39he80948d_0    conda-forge
decorator                 5.1.1              pyhd8ed1ab_0    conda-forge
defusedxml                0.7.1              pyhd8ed1ab_0    conda-forge
dill                      0.3.4              pyhd8ed1ab_0    conda-forge
distributed               2022.1.1         py39hf3d152e_0    conda-forge
entrypoints               0.4                pyhd8ed1ab_0    conda-forge
executing                 0.8.2              pyhd8ed1ab_0    conda-forge
flit-core                 3.6.0              pyhd8ed1ab_0    conda-forge
font-ttf-dejavu-sans-mono 2.37                 hab24e00_0    conda-forge
font-ttf-inconsolata      3.000                h77eed37_0    conda-forge
font-ttf-source-code-pro  2.038                h77eed37_0    conda-forge
font-ttf-ubuntu           0.83                 hab24e00_0    conda-forge
fontconfig                2.13.94              ha180cfb_0    conda-forge
fonts-conda-ecosystem     1                             0    conda-forge
fonts-conda-forge         1                             0    conda-forge
fonttools                 4.29.1           py39h3811e60_0    conda-forge
freetype                  2.10.4               h0708190_1    conda-forge
fribidi                   1.0.10               h36c2ea0_0    conda-forge
fsspec                    2022.1.0           pyhd8ed1ab_0    conda-forge
gcc_impl_linux-64         9.4.0               h03d3576_12    conda-forge
gcc_linux-64              9.4.0                h391b98a_4    conda-forge
gettext                   0.19.8.1          h73d1719_1008    conda-forge
gfortran_impl_linux-64    9.4.0               h0003116_12    conda-forge
gfortran_linux-64         9.4.0                hf0ab688_4    conda-forge
giflib                    5.2.1                h36c2ea0_2    conda-forge
gmp                       6.2.1                h58526e2_0    conda-forge
gmpy2                     2.1.2            py39h78fa15d_0    conda-forge
graphite2                 1.3.13            h58526e2_1001    conda-forge
greenlet                  1.1.2            py39he80948d_1    conda-forge
gsl                       2.7                  he838d99_0    conda-forge
gxx_impl_linux-64         9.4.0               h03d3576_12    conda-forge
gxx_linux-64              9.4.0                h0316aca_4    conda-forge
h5py                      3.6.0           nompi_py39h7e08c79_100    conda-forge
harfbuzz                  3.3.1                hb4a5f5f_0    conda-forge
hdf5                      1.12.1          nompi_h2750804_103    conda-forge
heapdict                  1.0.1                      py_0    conda-forge
icu                       69.1                 h9c3ff4c_0    conda-forge
idna                      3.3                pyhd8ed1ab_0    conda-forge
imagecodecs               2021.11.20       py39h571908b_1    conda-forge
imageio                   2.14.1             pyh239f2a4_0    conda-forge
importlib-metadata        4.10.1           py39hf3d152e_0    conda-forge
importlib_resources       5.4.0              pyhd8ed1ab_0    conda-forge
ipykernel                 6.8.0            py39hef51801_0    conda-forge
ipympl                    0.8.7              pyhd8ed1ab_0    conda-forge
ipython                   8.0.1            py39hf3d152e_0    conda-forge
ipython_genutils          0.2.0                      py_1    conda-forge
ipywidgets                7.6.5              pyhd8ed1ab_0    conda-forge
jbig                      2.1               h7f98852_2003    conda-forge
jedi                      0.18.1           py39hf3d152e_0    conda-forge
jinja2                    3.0.3              pyhd8ed1ab_0    conda-forge
joblib                    1.1.0              pyhd8ed1ab_0    conda-forge
jpeg                      9e                   h7f98852_0    conda-forge
json5                     0.9.5              pyh9f0ad1d_0    conda-forge
jsonschema                4.4.0              pyhd8ed1ab_0    conda-forge
jupyter_client            7.1.2              pyhd8ed1ab_0    conda-forge
jupyter_core              4.9.1            py39hf3d152e_1    conda-forge
jupyter_server            1.13.4             pyhd8ed1ab_0    conda-forge
jupyter_telemetry         0.1.0              pyhd8ed1ab_1    conda-forge
jupyterhub                2.1.1                hd8ed1ab_0    conda-forge
jupyterhub-base           2.1.1              pyhd8ed1ab_0    conda-forge
jupyterlab                3.2.8              pyhd8ed1ab_0    conda-forge
jupyterlab_pygments       0.1.2              pyh9f0ad1d_0    conda-forge
jupyterlab_server         2.10.3             pyhd8ed1ab_0    conda-forge
jupyterlab_widgets        1.0.2              pyhd8ed1ab_0    conda-forge
jxrlib                    1.1                  h7f98852_2    conda-forge
kernel-headers_linux-64   2.6.32              he073ed8_15    conda-forge
kiwisolver                1.3.2            py39h1a9c180_1    conda-forge
krb5                      1.19.2               hcc1bbae_3    conda-forge
lcms2                     2.12                 hddcbb42_0    conda-forge
ld_impl_linux-64          2.36.1               hea4e1c9_2    conda-forge
lerc                      3.0                  h9c3ff4c_0    conda-forge
libaec                    1.0.6                h9c3ff4c_0    conda-forge
libarchive                3.5.2                hccf745f_1    conda-forge
libblas                   3.9.0           13_linux64_openblas    conda-forge
libbrotlicommon           1.0.9                h7f98852_6    conda-forge
libbrotlidec              1.0.9                h7f98852_6    conda-forge
libbrotlienc              1.0.9                h7f98852_6    conda-forge
libcblas                  3.9.0           13_linux64_openblas    conda-forge
libcurl                   7.81.0               h2574ce0_0    conda-forge
libdeflate                1.8                  h7f98852_0    conda-forge
libedit                   3.1.20191231         he28a2e2_2    conda-forge
libev                     4.33                 h516909a_1    conda-forge
libffi                    3.4.2                h7f98852_5    conda-forge
libgcc-devel_linux-64     9.4.0               hd854feb_12    conda-forge
libgcc-ng                 11.2.0              h1d223b6_12    conda-forge
libgfortran-ng            11.2.0              h69a702a_12    conda-forge
libgfortran5              11.2.0              h5c6108e_12    conda-forge
libgit2                   1.3.0                hee63804_1    conda-forge
libglib                   2.70.2               h174f98d_1    conda-forge
libgomp                   11.2.0              h1d223b6_12    conda-forge
libiconv                  1.16                 h516909a_0    conda-forge
libimagequant             2.17.0               h7f98852_1    conda-forge
liblapack                 3.9.0           13_linux64_openblas    conda-forge
liblapacke                3.9.0           13_linux64_openblas    conda-forge
libllvm11                 11.1.0               hf817b99_2    conda-forge
libmamba                  0.20.0               h3985d26_0    conda-forge
libmambapy                0.20.0           py39h8bfa403_0    conda-forge
libnghttp2                1.46.0               h812cca2_0    conda-forge
libopenblas               0.3.18          pthreads_h8fe5266_0    conda-forge
libpng                    1.6.37               h21135ba_2    conda-forge
libprotobuf               3.19.4               h780b84a_0    conda-forge
libsanitizer              9.4.0               h79bfe98_12    conda-forge
libsodium                 1.0.18               h36c2ea0_1    conda-forge
libsolv                   0.7.19               h780b84a_5    conda-forge
libssh2                   1.10.0               ha56f1ee_2    conda-forge
libstdcxx-devel_linux-64  9.4.0               hd854feb_12    conda-forge
libstdcxx-ng              11.2.0              he4da1e4_12    conda-forge
libtiff                   4.3.0                h6f004c6_2    conda-forge
libuuid                   2.32.1            h7f98852_1000    conda-forge
libuv                     1.43.0               h7f98852_0    conda-forge
libwebp                   1.2.2                h3452ae3_0    conda-forge
libwebp-base              1.2.2                h7f98852_1    conda-forge
libxcb                    1.13              h7f98852_1004    conda-forge
libxml2                   2.9.12               h885dcf4_1    conda-forge
libzlib                   1.2.11            h36c2ea0_1013    conda-forge
libzopfli                 1.0.3                h9c3ff4c_0    conda-forge
llvm-openmp               12.0.1               h4bd325d_1    conda-forge
llvmlite                  0.38.0           py39h1bbdace_0    conda-forge
locket                    0.2.0                      py_2    conda-forge
lz4-c                     1.9.3                h9c3ff4c_1    conda-forge
lzo                       2.10              h516909a_1000    conda-forge
make                      4.3                  hd18ef5c_1    conda-forge
mako                      1.1.6              pyhd8ed1ab_0    conda-forge
mamba                     0.20.0           py39hfa8f2c8_0    conda-forge
markupsafe                2.0.1            py39h3811e60_1    conda-forge
matplotlib-base           3.5.1            py39h2fa2bec_0    conda-forge
matplotlib-inline         0.1.3              pyhd8ed1ab_0    conda-forge
mistune                   0.8.4           py39h3811e60_1005    conda-forge
mpc                       1.2.1                h9f54685_0    conda-forge
mpfr                      4.1.0                h9202a9a_1    conda-forge
mpmath                    1.2.1              pyhd8ed1ab_0    conda-forge
msgpack-python            1.0.3            py39h1a9c180_0    conda-forge
munkres                   1.1.4              pyh9f0ad1d_0    conda-forge
mypy_extensions           0.4.3            py39hf3d152e_4    conda-forge
nbclassic                 0.3.5              pyhd8ed1ab_0    conda-forge
nbclient                  0.5.10             pyhd8ed1ab_1    conda-forge
nbconvert                 6.4.1            py39hf3d152e_0    conda-forge
nbformat                  5.1.3              pyhd8ed1ab_0    conda-forge
ncurses                   6.2                  h58526e2_4    conda-forge
nest-asyncio              1.5.4              pyhd8ed1ab_0    conda-forge
networkx                  2.6.3              pyhd8ed1ab_1    conda-forge
nodejs                    14.18.3              h8ca31f7_2    conda-forge
nomkl                     1.0                  h5ca1d4c_0    conda-forge
notebook                  6.4.8              pyha770c72_0    conda-forge
numba                     0.55.0           py39h56b8d98_0    conda-forge
numexpr                   2.8.0           py39hbd72853_101    conda-forge
numpy                     1.21.5           py39haac66dc_0    conda-forge
oauthlib                  3.2.0              pyhd8ed1ab_0    conda-forge
openblas                  0.3.18          pthreads_h4748800_0    conda-forge
openjpeg                  2.4.0                hb52868f_1    conda-forge
openssl                   1.1.1l               h7f98852_0    conda-forge
packaging                 21.3               pyhd8ed1ab_0    conda-forge
pamela                    1.0.0                      py_0    conda-forge
pandas                    1.4.0            py39hde0f152_0    conda-forge
pandoc                    2.17.1.1             ha770c72_0    conda-forge
pandocfilters             1.5.0              pyhd8ed1ab_0    conda-forge
pango                     1.50.3               h9967ed3_0    conda-forge
parso                     0.8.3              pyhd8ed1ab_0    conda-forge
partd                     1.2.0              pyhd8ed1ab_0    conda-forge
pathspec                  0.9.0              pyhd8ed1ab_0    conda-forge
patsy                     0.5.2              pyhd8ed1ab_0    conda-forge
pcre                      8.45                 h9c3ff4c_0    conda-forge
pcre2                     10.37                h032f7d1_0    conda-forge
pexpect                   4.8.0              pyh9f0ad1d_2    conda-forge
pickleshare               0.7.5                   py_1003    conda-forge
pillow                    9.0.0            py39he69867a_0    conda-forge
pip                       22.0.3             pyhd8ed1ab_0    conda-forge
pixman                    0.40.0               h36c2ea0_0    conda-forge
platformdirs              2.3.0              pyhd8ed1ab_0    conda-forge
prometheus_client         0.13.1             pyhd8ed1ab_0    conda-forge
prompt-toolkit            3.0.26             pyha770c72_0    conda-forge
protobuf                  3.19.4           py39he80948d_0    conda-forge
psutil                    5.9.0            py39h3811e60_0    conda-forge
pthread-stubs             0.4               h36c2ea0_1001    conda-forge
ptyprocess                0.7.0              pyhd3deb0d_0    conda-forge
pure_eval                 0.2.2              pyhd8ed1ab_0    conda-forge
pybind11-abi              4                    hd8ed1ab_3    conda-forge
pycosat                   0.6.3           py39h3811e60_1009    conda-forge
pycparser                 2.21               pyhd8ed1ab_0    conda-forge
pycurl                    7.44.1           py39h72e3413_1    conda-forge
pygments                  2.11.2             pyhd8ed1ab_0    conda-forge
pyjwt                     2.3.0              pyhd8ed1ab_1    conda-forge
pyopenssl                 22.0.0             pyhd8ed1ab_0    conda-forge
pyparsing                 3.0.7              pyhd8ed1ab_0    conda-forge
pyrsistent                0.18.1           py39h3811e60_0    conda-forge
pysocks                   1.7.1            py39hf3d152e_4    conda-forge
pytables                  3.7.0            py39h2669a42_0    conda-forge
python                    3.9.7           hb7a2778_3_cpython    conda-forge
python-dateutil           2.8.2              pyhd8ed1ab_0    conda-forge
python-json-logger        2.0.1              pyh9f0ad1d_0    conda-forge
python-tzdata             2021.5             pyhd8ed1ab_0    conda-forge
python_abi                3.9                      2_cp39    conda-forge
pytz                      2021.3             pyhd8ed1ab_0    conda-forge
pytz-deprecation-shim     0.1.0.post0      py39hf3d152e_1    conda-forge
pywavelets                1.2.0            py39hce5d2b2_1    conda-forge
pyyaml                    6.0              py39h3811e60_3    conda-forge
pyzmq                     22.3.0           py39h37b5a0c_1    conda-forge
r-askpass                 1.1               r41hcfec24a_2    conda-forge
r-assertthat              0.2.1             r41hc72bb7e_2    conda-forge
r-backports               1.4.1             r41hcfec24a_0    conda-forge
r-base                    4.1.2                h2553ce4_1    conda-forge
r-base64enc               0.1_3           r41hcfec24a_1004    conda-forge
r-bit                     4.0.4             r41hcfec24a_0    conda-forge
r-bit64                   4.0.5             r41hcfec24a_0    conda-forge
r-bitops                  1.0_7             r41hcfec24a_0    conda-forge
r-blob                    1.2.2             r41hc72bb7e_0    conda-forge
r-brew                    1.0_6           r41hc72bb7e_1003    conda-forge
r-brio                    1.1.3             r41hcfec24a_0    conda-forge
r-broom                   0.7.12            r41hc72bb7e_0    conda-forge
r-bslib                   0.3.1             r41hc72bb7e_0    conda-forge
r-cachem                  1.0.6             r41hcfec24a_0    conda-forge
r-callr                   3.7.0             r41hc72bb7e_0    conda-forge
r-caret                   6.0_90            r41hcfec24a_0    conda-forge
r-cellranger              1.1.0           r41hc72bb7e_1004    conda-forge
r-class                   7.3_20            r41hcfec24a_0    conda-forge
r-cli                     3.1.1             r41h03ef668_0    conda-forge
r-clipr                   0.7.1             r41hc72bb7e_0    conda-forge
r-codetools               0.2_18            r41hc72bb7e_0    conda-forge
r-colorspace              2.0_2             r41hcfec24a_0    conda-forge
r-commonmark              1.7             r41hcfec24a_1002    conda-forge
r-conflicted              1.1.0             r41hc72bb7e_0    conda-forge
r-covr                    3.5.1             r41h03ef668_0    conda-forge
r-cpp11                   0.4.2             r41hc72bb7e_0    conda-forge
r-crayon                  1.4.2             r41hc72bb7e_0    conda-forge
r-credentials             1.3.2             r41hc72bb7e_0    conda-forge
r-crosstalk               1.2.0             r41hc72bb7e_0    conda-forge
r-curl                    4.3.2             r41hcfec24a_0    conda-forge
r-data.table              1.14.2            r41hcfec24a_0    conda-forge
r-dbi                     1.1.2             r41hc72bb7e_0    conda-forge
r-dbplyr                  2.1.1             r41hc72bb7e_0    conda-forge
r-desc                    1.4.0             r41hc72bb7e_0    conda-forge
r-devtools                2.4.3             r41hc72bb7e_0    conda-forge
r-dials                   0.1.0             r41hc72bb7e_1    conda-forge
r-dicedesign              1.9               r41hcfec24a_0    conda-forge
r-diffobj                 0.3.5             r41hcfec24a_0    conda-forge
r-digest                  0.6.29            r41h03ef668_0    conda-forge
r-dplyr                   1.0.7             r41h03ef668_0    conda-forge
r-dt                      0.20              r41hc72bb7e_0    conda-forge
r-dtplyr                  1.2.1             r41hc72bb7e_0    conda-forge
r-e1071                   1.7_9             r41h03ef668_0    conda-forge
r-ellipsis                0.3.2             r41hcfec24a_0    conda-forge
r-evaluate                0.14              r41hc72bb7e_2    conda-forge
r-fansi                   1.0.2             r41hcfec24a_0    conda-forge
r-farver                  2.1.0             r41h03ef668_0    conda-forge
r-fastmap                 1.1.0             r41h03ef668_0    conda-forge
r-fontawesome             0.2.2             r41hc72bb7e_0    conda-forge
r-forcats                 0.5.1             r41hc72bb7e_0    conda-forge
r-foreach                 1.5.2             r41hc72bb7e_0    conda-forge
r-forecast                8.16              r41h6dc32e9_0    conda-forge
r-fracdiff                1.5_1             r41hbfbffee_1    conda-forge
r-fs                      1.5.2             r41h03ef668_0    conda-forge
r-furrr                   0.2.3             r41hc72bb7e_0    conda-forge
r-future                  1.23.0            r41hc72bb7e_0    conda-forge
r-future.apply            1.8.1             r41hc72bb7e_0    conda-forge
r-gargle                  1.2.0             r41hc72bb7e_0    conda-forge
r-generics                0.1.2             r41hc72bb7e_0    conda-forge
r-gert                    1.5.0             r41h29657ab_0    conda-forge
r-ggplot2                 3.3.5             r41hc72bb7e_0    conda-forge
r-gh                      1.3.0             r41hc72bb7e_0    conda-forge
r-git2r                   0.29.0            r41hf628c3e_1    conda-forge
r-gitcreds                0.1.1             r41hc72bb7e_0    conda-forge
r-globals                 0.14.0            r41hc72bb7e_0    conda-forge
r-glue                    1.6.1             r41hcfec24a_0    conda-forge
r-googledrive             2.0.0             r41hc72bb7e_0    conda-forge
r-googlesheets4           1.0.0             r41h785f33e_0    conda-forge
r-gower                   1.0.0             r41hcfec24a_0    conda-forge
r-gpfit                   1.0_8             r41hc72bb7e_1    conda-forge
r-gtable                  0.3.0             r41hc72bb7e_3    conda-forge
r-hardhat                 0.2.0             r41hc72bb7e_0    conda-forge
r-haven                   2.4.3             r41h2713e49_0    conda-forge
r-hexbin                  1.28.2            r41h859d828_0    conda-forge
r-highr                   0.9               r41hc72bb7e_0    conda-forge
r-hms                     1.1.1             r41hc72bb7e_0    conda-forge
r-htmltools               0.5.2             r41h03ef668_0    conda-forge
r-htmlwidgets             1.5.4             r41hc72bb7e_0    conda-forge
r-httpuv                  1.6.5             r41h03ef668_0    conda-forge
r-httr                    1.4.2             r41hc72bb7e_0    conda-forge
r-ids                     1.0.1             r41hc72bb7e_1    conda-forge
r-infer                   1.0.0             r41hc72bb7e_0    conda-forge
r-ini                     0.3.1           r41hc72bb7e_1003    conda-forge
r-ipred                   0.9_12            r41hcfec24a_0    conda-forge
r-irdisplay               1.1               r41hd8ed1ab_0    conda-forge
r-irkernel                1.3               r41hc72bb7e_0    conda-forge
r-isoband                 0.2.5             r41h03ef668_0    conda-forge
r-iterators               1.0.13            r41hc72bb7e_0    conda-forge
r-jquerylib               0.1.4             r41hc72bb7e_0    conda-forge
r-jsonlite                1.7.3             r41hcfec24a_0    conda-forge
r-kernsmooth              2.23_20           r41h742201e_0    conda-forge
r-knitr                   1.37              r41hc72bb7e_1    conda-forge
r-labeling                0.4.2             r41hc72bb7e_1    conda-forge
r-later                   1.2.0             r41h03ef668_0    conda-forge
r-lattice                 0.20_45           r41hcfec24a_0    conda-forge
r-lava                    1.6.10            r41hc72bb7e_0    conda-forge
r-lazyeval                0.2.2             r41hcfec24a_2    conda-forge
r-lhs                     1.1.3             r41h03ef668_1    conda-forge
r-lifecycle               1.0.1             r41hc72bb7e_0    conda-forge
r-listenv                 0.8.0             r41hc72bb7e_1    conda-forge
r-lmtest                  0.9_39            r41h859d828_0    conda-forge
r-lubridate               1.8.0             r41h03ef668_0    conda-forge
r-magrittr                2.0.2             r41hcfec24a_0    conda-forge
r-mass                    7.3_55            r41hcfec24a_0    conda-forge
r-matrix                  1.4_0             r41he454529_0    conda-forge
r-memoise                 2.0.1             r41hc72bb7e_0    conda-forge
r-mgcv                    1.8_38            r41he454529_0    conda-forge
r-mime                    0.12              r41hcfec24a_0    conda-forge
r-modeldata               0.1.1             r41hc72bb7e_0    conda-forge
r-modelmetrics            1.2.2.2           r41h03ef668_1    conda-forge
r-modelr                  0.1.8             r41hc72bb7e_0    conda-forge
r-munsell                 0.5.0           r41hc72bb7e_1004    conda-forge
r-nlme                    3.1_155           r41h859d828_0    conda-forge
r-nnet                    7.3_17            r41hcfec24a_0    conda-forge
r-numderiv                2016.8_1.1        r41hc72bb7e_3    conda-forge
r-nycflights13            1.0.2             r41hc72bb7e_0    conda-forge
r-openssl                 1.4.6             r41he36bf35_0    conda-forge
r-parallelly              1.30.0            r41hc72bb7e_0    conda-forge
r-parsnip                 0.1.7             r41hc72bb7e_0    conda-forge
r-patchwork               1.1.1             r41hc72bb7e_0    conda-forge
r-pbdzmq                  0.3_6             r41h42bf92c_0    conda-forge
r-pillar                  1.7.0             r41hc72bb7e_0    conda-forge
r-pkgbuild                1.3.1             r41hc72bb7e_0    conda-forge
r-pkgconfig               2.0.3             r41hc72bb7e_1    conda-forge
r-pkgload                 1.2.4             r41h03ef668_0    conda-forge
r-plogr                   0.2.0           r41hc72bb7e_1003    conda-forge
r-plyr                    1.8.6             r41h03ef668_1    conda-forge
r-praise                  1.0.0           r41hc72bb7e_1005    conda-forge
r-prettyunits             1.1.1             r41hc72bb7e_1    conda-forge
r-proc                    1.18.0            r41h03ef668_0    conda-forge
r-processx                3.5.2             r41hcfec24a_0    conda-forge
r-prodlim                 2019.11.13        r41h03ef668_1    conda-forge
r-progress                1.2.2             r41hc72bb7e_2    conda-forge
r-progressr               0.10.0            r41hc72bb7e_0    conda-forge
r-promises                1.2.0.1           r41h03ef668_0    conda-forge
r-proxy                   0.4_26            r41hcfec24a_0    conda-forge
r-ps                      1.6.0             r41hcfec24a_0    conda-forge
r-purrr                   0.3.4             r41hcfec24a_1    conda-forge
r-quadprog                1.5_8             r41h742201e_3    conda-forge
r-quantmod                0.4.18            r41hc72bb7e_0    conda-forge
r-r6                      2.5.1             r41hc72bb7e_0    conda-forge
r-randomforest            4.6_14          r41h859d828_1004    conda-forge
r-rappdirs                0.3.3             r41hcfec24a_0    conda-forge
r-rcmdcheck               1.4.0             r41h785f33e_0    conda-forge
r-rcolorbrewer            1.1_2           r41h785f33e_1003    conda-forge
r-rcpp                    1.0.8             r41h03ef668_0    conda-forge
r-rcpparmadillo           0.10.8.1.0        r41h306847c_0    conda-forge
r-rcurl                   1.98_1.5          r41hcfec24a_0    conda-forge
r-readr                   2.1.2             r41h03ef668_0    conda-forge
r-readxl                  1.3.1             r41h2713e49_4    conda-forge
r-recipes                 0.1.17            r41hc72bb7e_0    conda-forge
r-rematch                 1.0.1           r41hc72bb7e_1004    conda-forge
r-rematch2                2.1.2             r41hc72bb7e_1    conda-forge
r-remotes                 2.4.2             r41hc72bb7e_0    conda-forge
r-repr                    1.1.4             r41h785f33e_0    conda-forge
r-reprex                  2.0.1             r41hc72bb7e_0    conda-forge
r-reshape2                1.4.4             r41h03ef668_1    conda-forge
r-rex                     1.2.1             r41hc72bb7e_0    conda-forge
r-rlang                   0.4.12            r41hcfec24a_0    conda-forge
r-rmarkdown               2.11              r41hc72bb7e_1    conda-forge
r-rodbc                   1.3_19            r41hcfec24a_0    conda-forge
r-roxygen2                7.1.2             r41h03ef668_0    conda-forge
r-rpart                   4.1.16            r41hcfec24a_0    conda-forge
r-rprojroot               2.0.2             r41hc72bb7e_0    conda-forge
r-rsample                 0.1.1             r41hc72bb7e_0    conda-forge
r-rsqlite                 2.2.8             r41h03ef668_0    conda-forge
r-rstudioapi              0.13              r41hc72bb7e_0    conda-forge
r-rversions               2.1.1             r41hc72bb7e_0    conda-forge
r-rvest                   1.0.2             r41hc72bb7e_0    conda-forge
r-sass                    0.4.0             r41h03ef668_0    conda-forge
r-scales                  1.1.1             r41hc72bb7e_0    conda-forge
r-selectr                 0.4_2             r41hc72bb7e_1    conda-forge
r-sessioninfo             1.2.2             r41hc72bb7e_0    conda-forge
r-shiny                   1.7.1             r41h785f33e_0    conda-forge
r-slider                  0.2.2             r41hcfec24a_0    conda-forge
r-sourcetools             0.1.7           r41h03ef668_1002    conda-forge
r-squarem                 2021.1            r41hc72bb7e_0    conda-forge
r-stringi                 1.7.6             r41h337692f_1    conda-forge
r-stringr                 1.4.0             r41hc72bb7e_2    conda-forge
r-survival                3.2_13            r41hcfec24a_0    conda-forge
r-sys                     3.4               r41hcfec24a_0    conda-forge
r-testthat                3.1.2             r41h03ef668_0    conda-forge
r-tibble                  3.1.6             r41hcfec24a_0    conda-forge
r-tidymodels              0.1.4             r41hc72bb7e_0    conda-forge
r-tidyr                   1.2.0             r41h03ef668_0    conda-forge
r-tidyselect              1.1.1             r41hc72bb7e_0    conda-forge
r-tidyverse               1.3.1             r41hc72bb7e_0    conda-forge
r-timedate                3043.102        r41hc72bb7e_1002    conda-forge
r-tinytex                 0.36              r41hc72bb7e_0    conda-forge
r-tseries                 0.10_49           r41h742201e_0    conda-forge
r-ttr                     0.24.3            r41hcfec24a_0    conda-forge
r-tune                    0.1.6             r41hc72bb7e_0    conda-forge
r-tzdb                    0.2.0             r41h03ef668_0    conda-forge
r-urca                    1.3_0           r41h859d828_1006    conda-forge
r-usethis                 2.1.5             r41hc72bb7e_0    conda-forge
r-utf8                    1.2.2             r41hcfec24a_0    conda-forge
r-uuid                    1.0_3             r41hcfec24a_0    conda-forge
r-vctrs                   0.3.8             r41hcfec24a_1    conda-forge
r-viridislite             0.4.0             r41hc72bb7e_0    conda-forge
r-vroom                   1.5.7             r41h03ef668_0    conda-forge
r-waldo                   0.3.1             r41hc72bb7e_0    conda-forge
r-warp                    0.2.0             r41hcfec24a_1    conda-forge
r-whisker                 0.4               r41hc72bb7e_1    conda-forge
r-withr                   2.4.3             r41hc72bb7e_0    conda-forge
r-workflows               0.2.4             r41hc72bb7e_0    conda-forge
r-workflowsets            0.1.0             r41hc72bb7e_0    conda-forge
r-xfun                    0.29              r41h03ef668_0    conda-forge
r-xml2                    1.3.3             r41h03ef668_0    conda-forge
r-xopen                   1.0.0           r41hc72bb7e_1003    conda-forge
r-xtable                  1.8_4             r41hc72bb7e_3    conda-forge
r-xts                     0.12.1            r41hcfec24a_0    conda-forge
r-yaml                    2.2.2             r41hcfec24a_0    conda-forge
r-yardstick               0.0.9             r41h03ef668_0    conda-forge
r-zip                     2.2.0             r41hcfec24a_0    conda-forge
r-zoo                     1.8_9             r41hcfec24a_1    conda-forge
readline                  8.1                  h46c0cb4_0    conda-forge
reproc                    14.2.3               h7f98852_0    conda-forge
reproc-cpp                14.2.3               h9c3ff4c_0    conda-forge
requests                  2.27.1             pyhd8ed1ab_0    conda-forge
rpy2                      3.4.5           py39r41hce5d2b2_3    conda-forge
ruamel.yaml               0.17.19          py39h3811e60_0    conda-forge
ruamel.yaml.clib          0.2.6            py39h3811e60_0    conda-forge
ruamel_yaml               0.15.80         py39h3811e60_1006    conda-forge
scikit-image              0.19.1           py39hde0f152_0    conda-forge
scikit-learn              1.0.2            py39h4dfa638_0    conda-forge
scipy                     1.7.3            py39hee8e79c_0    conda-forge
seaborn                   0.11.2               hd8ed1ab_0    conda-forge
seaborn-base              0.11.2             pyhd8ed1ab_0    conda-forge
sed                       4.8                  he412f7d_0    conda-forge
send2trash                1.8.0              pyhd8ed1ab_0    conda-forge
setuptools                59.8.0           py39hf3d152e_0    conda-forge
simplegeneric             0.8.1                      py_1    conda-forge
six                       1.16.0             pyh6c4a22f_0    conda-forge
snappy                    1.1.8                he1b5a44_3    conda-forge
sniffio                   1.2.0            py39hf3d152e_2    conda-forge
sortedcontainers          2.4.0              pyhd8ed1ab_0    conda-forge
soupsieve                 2.3.1              pyhd8ed1ab_0    conda-forge
sqlalchemy                1.4.31           py39h3811e60_0    conda-forge
sqlite                    3.37.0               h9cd32fc_0    conda-forge
stack_data                0.1.4              pyhd8ed1ab_0    conda-forge
statsmodels               0.13.1           py39hce5d2b2_0    conda-forge
sympy                     1.9              py39hf3d152e_1    conda-forge
sysroot_linux-64          2.12                he073ed8_15    conda-forge
tblib                     1.7.0              pyhd8ed1ab_0    conda-forge
terminado                 0.13.1           py39hf3d152e_0    conda-forge
testpath                  0.5.0              pyhd8ed1ab_0    conda-forge
threadpoolctl             3.1.0              pyh8a188c0_0    conda-forge
tifffile                  2021.11.2          pyhd8ed1ab_0    conda-forge
tk                        8.6.11               h27826a3_1    conda-forge
tktable                   2.10                 hb7b940f_3    conda-forge
tomli                     2.0.0              pyhd8ed1ab_1    conda-forge
toolz                     0.11.2             pyhd8ed1ab_0    conda-forge
tornado                   6.1              py39h3811e60_2    conda-forge
tqdm                      4.62.3             pyhd8ed1ab_0    conda-forge
traitlets                 5.1.1              pyhd8ed1ab_0    conda-forge
typed-ast                 1.5.2            py39h3811e60_0    conda-forge
typing_extensions         4.0.1              pyha770c72_0    conda-forge
tzdata                    2021e                he74cb21_0    conda-forge
tzlocal                   4.1              py39hf3d152e_1    conda-forge
unicodedata2              14.0.0           py39h3811e60_0    conda-forge
unixodbc                  2.3.9                hb166930_0    conda-forge
urllib3                   1.26.8             pyhd8ed1ab_1    conda-forge
wcwidth                   0.2.5              pyh9f0ad1d_2    conda-forge
webencodings              0.5.1                      py_1    conda-forge
websocket-client          1.2.3              pyhd8ed1ab_0    conda-forge
wheel                     0.37.1             pyhd8ed1ab_0    conda-forge
widgetsnbextension        3.5.2            py39hf3d152e_1    conda-forge
xlrd                      2.0.1              pyhd8ed1ab_3    conda-forge
xorg-kbproto              1.0.7             h7f98852_1002    conda-forge
xorg-libice               1.0.10               h7f98852_0    conda-forge
xorg-libsm                1.2.3             hd9c2040_1000    conda-forge
xorg-libx11               1.7.2                h7f98852_0    conda-forge
xorg-libxau               1.0.9                h7f98852_0    conda-forge
xorg-libxdmcp             1.1.3                h7f98852_0    conda-forge
xorg-libxext              1.3.4                h7f98852_1    conda-forge
xorg-libxrender           0.9.10            h7f98852_1003    conda-forge
xorg-libxt                1.2.1                h7f98852_2    conda-forge
xorg-renderproto          0.11.1            h7f98852_1002    conda-forge
xorg-xextproto            7.3.0             h7f98852_1002    conda-forge
xorg-xproto               7.0.31            h7f98852_1007    conda-forge
xz                        5.2.5                h516909a_1    conda-forge
yaml                      0.2.5                h7f98852_2    conda-forge
yaml-cpp                  0.6.3                he1b5a44_4    conda-forge
zeromq                    4.3.4                h9c3ff4c_1    conda-forge
zfp                       0.5.5                h9c3ff4c_8    conda-forge
zict                      2.0.0                      py_0    conda-forge
zipp                      3.7.0              pyhd8ed1ab_1    conda-forge
zlib                      1.2.11            h36c2ea0_1013    conda-forge
zstd                      1.5.2                ha95c52a_0    conda-forge
```

## Apt Packages

```

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
adduser/now 3.118ubuntu2 all [installed,local]
adwaita-icon-theme/now 3.36.1-2ubuntu0.20.04.2 all [installed,local]
apt/now 2.0.6 amd64 [installed,local]
base-files/now 11ubuntu5.4 amd64 [installed,local]
base-passwd/now 3.5.47 amd64 [installed,local]
bash/now 5.0-6ubuntu1.1 amd64 [installed,local]
binutils-common/now 2.34-6ubuntu1.3 amd64 [installed,local]
binutils-x86-64-linux-gnu/now 2.34-6ubuntu1.3 amd64 [installed,local]
binutils/now 2.34-6ubuntu1.3 amd64 [installed,local]
bsdutils/now 1:2.34-0.1ubuntu9.1 amd64 [installed,local]
bzip2/now 1.0.8-2 amd64 [installed,local]
ca-certificates/now 20210119~20.04.2 all [installed,local]
cm-super-minimal/now 0.3.4-15 all [installed,local]
cm-super/now 0.3.4-15 all [installed,local]
coreutils/now 8.30-3ubuntu2 amd64 [installed,local]
cpp-9/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
cpp/now 4:9.3.0-1ubuntu2 amd64 [installed,local]
dash/now 0.5.10.2-6 amd64 [installed,local]
debconf/now 1.5.73 all [installed,local]
debianutils/now 4.9.1 amd64 [installed,local]
dictionaries-common/now 1.28.1 all [installed,local]
diffutils/now 1:3.7-3 amd64 [installed,local]
dpkg/now 1.19.7ubuntu3 amd64 [installed,local]
dvipng/now 1.15-1.1 amd64 [installed,local]
e2fsprogs/now 1.45.5-2ubuntu1 amd64 [installed,local]
emacsen-common/now 3.0.4 all [installed,local]
fdisk/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
ffmpeg/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
findutils/now 4.7.0-1ubuntu1 amd64 [installed,local]
fontconfig-config/now 2.13.1-2ubuntu3 all [installed,local]
fontconfig/now 2.13.1-2ubuntu3 amd64 [installed,local]
fonts-dejavu-core/now 2.37-1 all [installed,local]
fonts-dejavu-extra/now 2.37-1 all [installed,local]
fonts-dejavu/now 2.37-1 all [installed,local]
fonts-liberation/now 1:1.07.4-11 all [installed,local]
fonts-lmodern/now 2.004.5-6 all [installed,local]
fonts-urw-base35/now 20170801.1-3 all [installed,local]
gcc-10-base/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
gcc-9-base/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
gcc-9/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
gcc/now 4:9.3.0-1ubuntu2 amd64 [installed,local]
gfortran-9/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
gfortran/now 4:9.3.0-1ubuntu2 amd64 [installed,local]
ghostscript/now 9.50~dfsg-5ubuntu4.5 amd64 [installed,local]
git-man/now 1:2.25.1-1ubuntu3.2 all [installed,local]
git/now 1:2.25.1-1ubuntu3.2 amd64 [installed,local]
gpgv/now 2.2.19-3ubuntu2.1 amd64 [installed,local]
grep/now 3.4-1 amd64 [installed,local]
gtk-update-icon-cache/now 3.24.20-0ubuntu1 amd64 [installed,local]
gzip/now 1.10-0ubuntu4 amd64 [installed,local]
hicolor-icon-theme/now 0.17-2 all [installed,local]
hostname/now 3.23 amd64 [installed,local]
humanity-icon-theme/now 0.6.15 all [installed,local]
hunspell-en-us/now 1:2018.04.16-1 all [installed,local]
imagemagick-6-common/now 8:6.9.10.23+dfsg-2.1ubuntu11.4 all [installed,local]
init-system-helpers/now 1.57 all [installed,local]
inkscape/now 0.92.5-1ubuntu1.1 amd64 [installed,local]
libacl1/now 2.2.53-6 amd64 [installed,local]
libaom0/now 1.0.0.errata1-3build1 amd64 [installed,local]
libapache-pom-java/now 18-1 all [installed,local]
libapparmor1/now 2.13.3-7ubuntu5.1 amd64 [installed,local]
libapt-pkg6.0/now 2.0.6 amd64 [installed,local]
libasan5/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
libasn1-8-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libasound2-data/now 1.2.2-2.1ubuntu2.5 all [installed,local]
libasound2/now 1.2.2-2.1ubuntu2.5 amd64 [installed,local]
libaspell15/now 0.60.8-1ubuntu0.1 amd64 [installed,local]
libass9/now 1:0.14.0-2 amd64 [installed,local]
libasyncns0/now 0.8-6 amd64 [installed,local]
libatk1.0-0/now 2.35.1-1ubuntu2 amd64 [installed,local]
libatk1.0-data/now 2.35.1-1ubuntu2 all [installed,local]
libatkmm-1.6-1v5/now 2.28.0-2build1 amd64 [installed,local]
libatomic1/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libattr1/now 1:2.4.48-5 amd64 [installed,local]
libaudit-common/now 1:2.8.5-2ubuntu6 all [installed,local]
libaudit1/now 1:2.8.5-2ubuntu6 amd64 [installed,local]
libavahi-client3/now 0.7-4ubuntu7.1 amd64 [installed,local]
libavahi-common-data/now 0.7-4ubuntu7.1 amd64 [installed,local]
libavahi-common3/now 0.7-4ubuntu7.1 amd64 [installed,local]
libavc1394-0/now 0.5.4-5 amd64 [installed,local]
libavcodec58/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libavdevice58/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libavfilter7/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libavformat58/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libavresample4/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libavutil56/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libbinutils/now 2.34-6ubuntu1.3 amd64 [installed,local]
libblkid1/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
libbluray2/now 1:1.2.0-1 amd64 [installed,local]
libbrotli1/now 1.0.7-6ubuntu0.1 amd64 [installed,local]
libbs2b0/now 3.1.0+dfsg-2.2build1 amd64 [installed,local]
libbsd0/now 0.10.0-1 amd64 [installed,local]
libbz2-1.0/now 1.0.8-2 amd64 [installed,local]
libc-bin/now 2.31-0ubuntu9.2 amd64 [installed,local]
libc-dev-bin/now 2.31-0ubuntu9.2 amd64 [installed,local]
libc6-dev/now 2.31-0ubuntu9.2 amd64 [installed,local]
libc6/now 2.31-0ubuntu9.2 amd64 [installed,local]
libcaca0/now 0.99.beta19-2.1ubuntu1.20.04.2 amd64 [installed,local]
libcairo-gobject2/now 1.16.0-4ubuntu1 amd64 [installed,local]
libcairo2/now 1.16.0-4ubuntu1 amd64 [installed,local]
libcairomm-1.0-1v5/now 1.12.2-4build1 amd64 [installed,local]
libcap-ng0/now 0.7.9-2.1build1 amd64 [installed,local]
libcbor0.6/now 0.6.0-0ubuntu1 amd64 [installed,local]
libcc1-0/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libcdio-cdda2/now 10.2+2.0.0-1 amd64 [installed,local]
libcdio-paranoia2/now 10.2+2.0.0-1 amd64 [installed,local]
libcdio18/now 2.0.0-2 amd64 [installed,local]
libcdr-0.1-1/now 0.1.6-1build2 amd64 [installed,local]
libchromaprint1/now 1.4.3-3build1 amd64 [installed,local]
libcodec2-0.9/now 0.9.2-2 amd64 [installed,local]
libcom-err2/now 1.45.5-2ubuntu1 amd64 [installed,local]
libcommons-logging-java/now 1.2-2 all [installed,local]
libcommons-parent-java/now 43-1 all [installed,local]
libcrypt-dev/now 1:4.4.10-10ubuntu4 amd64 [installed,local]
libcrypt1/now 1:4.4.10-10ubuntu4 amd64 [installed,local]
libctf-nobfd0/now 2.34-6ubuntu1.3 amd64 [installed,local]
libctf0/now 2.34-6ubuntu1.3 amd64 [installed,local]
libcups2/now 2.3.1-9ubuntu1.1 amd64 [installed,local]
libcurl3-gnutls/now 7.68.0-1ubuntu2.7 amd64 [installed,local]
libdatrie1/now 0.2.12-3 amd64 [installed,local]
libdb5.3/now 5.3.28+dfsg1-0.6ubuntu2 amd64 [installed,local]
libdbus-1-3/now 1.12.16-2ubuntu2.1 amd64 [installed,local]
libdbus-glib-1-2/now 0.110-5fakssync1 amd64 [installed,local]
libdc1394-22/now 2.2.5-2.1 amd64 [installed,local]
libdebconfclient0/now 0.251ubuntu1 amd64 [installed,local]
libdrm-amdgpu1/now 2.4.105-3~20.04.2 amd64 [installed,local]
libdrm-common/now 2.4.105-3~20.04.2 all [installed,local]
libdrm-intel1/now 2.4.105-3~20.04.2 amd64 [installed,local]
libdrm-nouveau2/now 2.4.105-3~20.04.2 amd64 [installed,local]
libdrm-radeon1/now 2.4.105-3~20.04.2 amd64 [installed,local]
libdrm2/now 2.4.105-3~20.04.2 amd64 [installed,local]
libedit2/now 3.1-20191231-1 amd64 [installed,local]
libelf1/now 0.176-1.1build1 amd64 [installed,local]
libenchant-2-2/now 2.2.8-1ubuntu0.20.04.1 amd64 [installed,local]
liberror-perl/now 0.17029-1 all [installed,local]
libexpat1/now 2.2.9-1build1 amd64 [installed,local]
libext2fs2/now 1.45.5-2ubuntu1 amd64 [installed,local]
libfdisk1/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
libffi7/now 3.3-4 amd64 [installed,local]
libfftw3-double3/now 3.3.8-2ubuntu1 amd64 [installed,local]
libfido2-1/now 1.3.1-1ubuntu2 amd64 [installed,local]
libflac8/now 1.3.3-1build1 amd64 [installed,local]
libflite1/now 2.1-release-3 amd64 [installed,local]
libfontbox-java/now 1:1.8.16-2 all [installed,local]
libfontconfig1/now 2.13.1-2ubuntu3 amd64 [installed,local]
libfontenc1/now 1:1.1.4-0ubuntu1 amd64 [installed,local]
libfreetype6/now 2.10.1-2ubuntu0.1 amd64 [installed,local]
libfribidi0/now 1.0.8-2 amd64 [installed,local]
libgc1c2/now 1:7.6.4-0.4ubuntu1 amd64 [installed,local]
libgcc-9-dev/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
libgcc-s1/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libgcrypt20/now 1.8.5-5ubuntu1.1 amd64 [installed,local]
libgd3/now 2.2.5-5.2ubuntu2.1 amd64 [installed,local]
libgdbm-compat4/now 1.18.1-5 amd64 [installed,local]
libgdbm6/now 1.18.1-5 amd64 [installed,local]
libgdk-pixbuf2.0-0/now 2.40.0+dfsg-3ubuntu0.2 amd64 [installed,local]
libgdk-pixbuf2.0-common/now 2.40.0+dfsg-3ubuntu0.2 all [installed,local]
libgfortran-9-dev/now 9.3.0-17ubuntu1~20.04 amd64 [installed,local]
libgfortran5/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libgl1-mesa-dri/now 21.0.3-0ubuntu0.3~20.04.5 amd64 [installed,local]
libgl1/now 1.3.2-1~ubuntu0.20.04.1 amd64 [installed,local]
libglapi-mesa/now 21.0.3-0ubuntu0.3~20.04.5 amd64 [installed,local]
libglib2.0-0/now 2.64.6-1~ubuntu20.04.4 amd64 [installed,local]
libglibmm-2.4-1v5/now 2.64.2-1 amd64 [installed,local]
libglvnd0/now 1.3.2-1~ubuntu0.20.04.1 amd64 [installed,local]
libglx-mesa0/now 21.0.3-0ubuntu0.3~20.04.5 amd64 [installed,local]
libglx0/now 1.3.2-1~ubuntu0.20.04.1 amd64 [installed,local]
libgme0/now 0.6.2-1build1 amd64 [installed,local]
libgmp10/now 2:6.2.0+dfsg-4 amd64 [installed,local]
libgnutls30/now 3.6.13-2ubuntu1.6 amd64 [installed,local]
libgomp1/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libgpg-error0/now 1.37-1 amd64 [installed,local]
libgraphite2-3/now 1.3.13-11build1 amd64 [installed,local]
libgs9-common/now 9.50~dfsg-5ubuntu4.5 all [installed,local]
libgs9/now 9.50~dfsg-5ubuntu4.5 amd64 [installed,local]
libgsl23/now 2.5+dfsg-6build1 amd64 [installed,local]
libgslcblas0/now 2.5+dfsg-6build1 amd64 [installed,local]
libgsm1/now 1.0.18-2 amd64 [installed,local]
libgssapi-krb5-2/now 1.17-6ubuntu4.1 amd64 [installed,local]
libgssapi3-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libgtk2.0-0/now 2.24.32-4ubuntu4 amd64 [installed,local]
libgtk2.0-common/now 2.24.32-4ubuntu4 all [installed,local]
libgtkmm-2.4-1v5/now 1:2.24.5-4ubuntu2 amd64 [installed,local]
libgtkspell0/now 2.0.16-1.3 amd64 [installed,local]
libharfbuzz-icu0/now 2.6.4-1ubuntu4 amd64 [installed,local]
libharfbuzz0b/now 2.6.4-1ubuntu4 amd64 [installed,local]
libhcrypto4-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libheimbase1-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libheimntlm0-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libhogweed5/now 3.5.1+really3.5.1-2ubuntu0.2 amd64 [installed,local]
libhunspell-1.7-0/now 1.7.0-2build2 amd64 [installed,local]
libhx509-5-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libice6/now 2:1.0.10-0ubuntu1 amd64 [installed,local]
libicu66/now 66.1-2ubuntu2.1 amd64 [installed,local]
libidn11/now 1.33-2.2ubuntu2 amd64 [installed,local]
libidn2-0/now 2.2.0-2 amd64 [installed,local]
libiec61883-0/now 1.2.0-3 amd64 [installed,local]
libijs-0.35/now 0.35-15 amd64 [installed,local]
libisl22/now 0.22.1-1 amd64 [installed,local]
libitm1/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libjack-jackd2-0/now 1.9.12~dfsg-2ubuntu2 amd64 [installed,local]
libjbig0/now 2.1-3.1build1 amd64 [installed,local]
libjbig2dec0/now 0.18-1ubuntu1 amd64 [installed,local]
libjpeg-turbo8/now 2.0.3-0ubuntu1.20.04.1 amd64 [installed,local]
libjpeg8/now 8c-2ubuntu8 amd64 [installed,local]
libk5crypto3/now 1.17-6ubuntu4.1 amd64 [installed,local]
libkeyutils1/now 1.6-6ubuntu1 amd64 [installed,local]
libkpathsea6/now 2019.20190605.51237-3build2 amd64 [installed,local]
libkrb5-26-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libkrb5-3/now 1.17-6ubuntu4.1 amd64 [installed,local]
libkrb5support0/now 1.17-6ubuntu4.1 amd64 [installed,local]
liblcms2-2/now 2.9-4 amd64 [installed,local]
libldap-2.4-2/now 2.4.49+dfsg-2ubuntu1.8 amd64 [installed,local]
libldap-common/now 2.4.49+dfsg-2ubuntu1.8 all [installed,local]
liblilv-0-0/now 0.24.6-1ubuntu0.1 amd64 [installed,local]
libllvm12/now 1:12.0.0-3ubuntu1~20.04.4 amd64 [installed,local]
liblqr-1-0/now 0.4.2-2.1 amd64 [installed,local]
liblsan0/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libltdl7/now 2.4.6-14 amd64 [installed,local]
liblz4-1/now 1.9.2-2ubuntu0.20.04.1 amd64 [installed,local]
liblzma5/now 5.2.4-1ubuntu1 amd64 [installed,local]
libmagick++-6.q16-8/now 8:6.9.10.23+dfsg-2.1ubuntu11.4 amd64 [installed,local]
libmagickcore-6.q16-6/now 8:6.9.10.23+dfsg-2.1ubuntu11.4 amd64 [installed,local]
libmagickwand-6.q16-6/now 8:6.9.10.23+dfsg-2.1ubuntu11.4 amd64 [installed,local]
libmount1/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
libmp3lame0/now 3.100-3 amd64 [installed,local]
libmpc3/now 1.1.0-1 amd64 [installed,local]
libmpdec2/now 2.4.2-3 amd64 [installed,local]
libmpfr6/now 4.0.2-1 amd64 [installed,local]
libmpg123-0/now 1.25.13-1 amd64 [installed,local]
libmysofa1/now 1.0~dfsg0-1 amd64 [installed,local]
libncurses6/now 6.2-0ubuntu2 amd64 [installed,local]
libncursesw6/now 6.2-0ubuntu2 amd64 [installed,local]
libnettle7/now 3.5.1+really3.5.1-2ubuntu0.2 amd64 [installed,local]
libnghttp2-14/now 1.40.0-1build1 amd64 [installed,local]
libnorm1/now 1.5.8+dfsg2-2build1 amd64 [installed,local]
libnspr4/now 2:4.25-1 amd64 [installed,local]
libnss3/now 2:3.49.1-1ubuntu1.6 amd64 [installed,local]
libnuma1/now 2.0.12-1 amd64 [installed,local]
libogg0/now 1.3.4-0ubuntu1 amd64 [installed,local]
libopenal-data/now 1:1.19.1-1 all [installed,local]
libopenal1/now 1:1.19.1-1 amd64 [installed,local]
libopenjp2-7/now 2.3.1-1ubuntu4.20.04.1 amd64 [installed,local]
libopenmpt0/now 0.4.11-1build1 amd64 [installed,local]
libopus0/now 1.3.1-0ubuntu1 amd64 [installed,local]
libp11-kit0/now 0.23.20-1ubuntu0.1 amd64 [installed,local]
libpam-modules-bin/now 1.3.1-5ubuntu4.3 amd64 [installed,local]
libpam-modules/now 1.3.1-5ubuntu4.3 amd64 [installed,local]
libpam-runtime/now 1.3.1-5ubuntu4.3 all [installed,local]
libpam0g/now 1.3.1-5ubuntu4.3 amd64 [installed,local]
libpango-1.0-0/now 1.44.7-2ubuntu4 amd64 [installed,local]
libpangocairo-1.0-0/now 1.44.7-2ubuntu4 amd64 [installed,local]
libpangoft2-1.0-0/now 1.44.7-2ubuntu4 amd64 [installed,local]
libpangomm-1.4-1v5/now 2.42.0-2build1 amd64 [installed,local]
libpaper-utils/now 1.1.28 amd64 [installed,local]
libpaper1/now 1.1.28 amd64 [installed,local]
libpciaccess0/now 0.16-0ubuntu1 amd64 [installed,local]
libpcre2-8-0/now 10.34-7 amd64 [installed,local]
libpcre3/now 2:8.39-12build1 amd64 [installed,local]
libpdfbox-java/now 1:1.8.16-2 all [installed,local]
libperl5.30/now 5.30.0-9ubuntu0.2 amd64 [installed,local]
libpgm-5.2-0/now 5.2.122~dfsg-3ubuntu1 amd64 [installed,local]
libpixman-1-0/now 0.38.4-0ubuntu1 amd64 [installed,local]
libpng16-16/now 1.6.37-2 amd64 [installed,local]
libpoppler-glib8/now 0.86.1-0ubuntu1 amd64 [installed,local]
libpoppler97/now 0.86.1-0ubuntu1 amd64 [installed,local]
libpopt0/now 1.16-14 amd64 [installed,local]
libpostproc55/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libpotrace0/now 1.16-2 amd64 [installed,local]
libprocps8/now 2:3.3.16-1ubuntu2.3 amd64 [installed,local]
libpsl5/now 0.21.0-1ubuntu1 amd64 [installed,local]
libptexenc1/now 2019.20190605.51237-3build2 amd64 [installed,local]
libpthread-stubs0-dev/now 0.4-1 amd64 [installed,local]
libpulse0/now 1:13.99.1-1ubuntu3.13 amd64 [installed,local]
libpython2-stdlib/now 2.7.17-2ubuntu4 amd64 [installed,local]
libpython2.7-minimal/now 2.7.18-1~20.04.1 amd64 [installed,local]
libpython2.7-stdlib/now 2.7.18-1~20.04.1 amd64 [installed,local]
libpython3-stdlib/now 3.8.2-0ubuntu2 amd64 [installed,local]
libpython3.8-minimal/now 3.8.10-0ubuntu1~20.04.2 amd64 [installed,local]
libpython3.8-stdlib/now 3.8.10-0ubuntu1~20.04.2 amd64 [installed,local]
libquadmath0/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libraw1394-11/now 2.1.2-1 amd64 [installed,local]
libreadline8/now 8.0-4 amd64 [installed,local]
librevenge-0.0-0/now 0.0.4-6ubuntu5 amd64 [installed,local]
libroken18-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
librsvg2-2/now 2.48.9-1ubuntu0.20.04.1 amd64 [installed,local]
librsvg2-common/now 2.48.9-1ubuntu0.20.04.1 amd64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-2build1 amd64 [installed,local]
librubberband2/now 1.8.2-1build1 amd64 [installed,local]
libsamplerate0/now 0.1.9-2 amd64 [installed,local]
libsasl2-2/now 2.1.27+dfsg-2 amd64 [installed,local]
libsasl2-modules-db/now 2.1.27+dfsg-2 amd64 [installed,local]
libsdl2-2.0-0/now 2.0.10+dfsg1-3 amd64 [installed,local]
libseccomp2/now 2.5.1-1ubuntu1~20.04.2 amd64 [installed,local]
libselinux1/now 3.0-1build2 amd64 [installed,local]
libsemanage-common/now 3.0-1build2 all [installed,local]
libsemanage1/now 3.0-1build2 amd64 [installed,local]
libsensors-config/now 1:3.6.0-2ubuntu1 all [installed,local]
libsensors5/now 1:3.6.0-2ubuntu1 amd64 [installed,local]
libsepol1/now 3.0-1 amd64 [installed,local]
libserd-0-0/now 0.30.2-1 amd64 [installed,local]
libshine3/now 3.1.1-2 amd64 [installed,local]
libsigc++-2.0-0v5/now 2.10.2-1build1 amd64 [installed,local]
libslang2/now 2.3.2-4 amd64 [installed,local]
libsm6/now 2:1.2.3-1 amd64 [installed,local]
libsmartcols1/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
libsnappy1v5/now 1.1.8-1build1 amd64 [installed,local]
libsndfile1/now 1.0.28-7ubuntu0.1 amd64 [installed,local]
libsndio7.0/now 1.5.0-3 amd64 [installed,local]
libsodium23/now 1.0.18-1 amd64 [installed,local]
libsord-0-0/now 0.16.4-1 amd64 [installed,local]
libsoxr0/now 0.1.3-2build1 amd64 [installed,local]
libspeex1/now 1.2~rc1.2-1.1ubuntu1 amd64 [installed,local]
libsqlite3-0/now 3.31.1-4ubuntu0.2 amd64 [installed,local]
libsratom-0-0/now 0.6.4-1 amd64 [installed,local]
libss2/now 1.45.5-2ubuntu1 amd64 [installed,local]
libssh-4/now 0.9.3-2ubuntu2.2 amd64 [installed,local]
libssh-gcrypt-4/now 0.9.3-2ubuntu2.2 amd64 [installed,local]
libssl1.1/now 1.1.1f-1ubuntu2.10 amd64 [installed,local]
libstdc++6/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libswresample3/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libswscale5/now 7:4.2.4-1ubuntu0.1 amd64 [installed,local]
libsynctex2/now 2019.20190605.51237-3build2 amd64 [installed,local]
libsystemd0/now 245.4-4ubuntu3.15 amd64 [installed,local]
libtasn1-6/now 4.16.0-2 amd64 [installed,local]
libteckit0/now 2.5.8+ds2-5ubuntu2 amd64 [installed,local]
libtexlua53/now 2019.20190605.51237-3build2 amd64 [installed,local]
libtexluajit2/now 2019.20190605.51237-3build2 amd64 [installed,local]
libtext-iconv-perl/now 1.7-7 amd64 [installed,local]
libthai-data/now 0.1.28-3 all [installed,local]
libthai0/now 0.1.28-3 amd64 [installed,local]
libtheora0/now 1.1.1+dfsg.1-15ubuntu2 amd64 [installed,local]
libtiff5/now 4.1.0+git191117-2ubuntu0.20.04.2 amd64 [installed,local]
libtinfo6/now 6.2-0ubuntu2 amd64 [installed,local]
libtsan0/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libtwolame0/now 0.4.0-2 amd64 [installed,local]
libubsan1/now 10.3.0-1ubuntu1~20.04 amd64 [installed,local]
libudev1/now 245.4-4ubuntu3.15 amd64 [installed,local]
libunistring2/now 0.9.10-2 amd64 [installed,local]
libusb-1.0-0/now 2:1.0.23-2build1 amd64 [installed,local]
libuuid1/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
libva-drm2/now 2.7.0-2 amd64 [installed,local]
libva-x11-2/now 2.7.0-2 amd64 [installed,local]
libva2/now 2.7.0-2 amd64 [installed,local]
libvdpau1/now 1.3-1ubuntu2 amd64 [installed,local]
libvidstab1.1/now 1.1.0-2 amd64 [installed,local]
libvisio-0.1-1/now 0.1.7-1build2 amd64 [installed,local]
libvorbis0a/now 1.3.6-2ubuntu1 amd64 [installed,local]
libvorbisenc2/now 1.3.6-2ubuntu1 amd64 [installed,local]
libvorbisfile3/now 1.3.6-2ubuntu1 amd64 [installed,local]
libvpx6/now 1.8.2-1build1 amd64 [installed,local]
libvulkan1/now 1.2.131.2-1 amd64 [installed,local]
libwavpack1/now 5.2.0-1ubuntu0.1 amd64 [installed,local]
libwayland-client0/now 1.18.0-1 amd64 [installed,local]
libwayland-cursor0/now 1.18.0-1 amd64 [installed,local]
libwayland-egl1/now 1.18.0-1 amd64 [installed,local]
libwebp6/now 0.6.1-2ubuntu0.20.04.1 amd64 [installed,local]
libwebpmux3/now 0.6.1-2ubuntu0.20.04.1 amd64 [installed,local]
libwind0-heimdal/now 7.7.0+dfsg-1ubuntu1 amd64 [installed,local]
libwpd-0.10-10/now 0.10.3-1build1 amd64 [installed,local]
libwpg-0.3-3/now 0.3.3-1build1 amd64 [installed,local]
libwrap0/now 7.6.q-30 amd64 [installed,local]
libx11-6/now 2:1.6.9-2ubuntu1.2 amd64 [installed,local]
libx11-data/now 2:1.6.9-2ubuntu1.2 all [installed,local]
libx11-dev/now 2:1.6.9-2ubuntu1.2 amd64 [installed,local]
libx11-xcb1/now 2:1.6.9-2ubuntu1.2 amd64 [installed,local]
libx264-155/now 2:0.155.2917+git0a84d98-2 amd64 [installed,local]
libx265-179/now 3.2.1-1build1 amd64 [installed,local]
libxau-dev/now 1:1.0.9-0ubuntu1 amd64 [installed,local]
libxau6/now 1:1.0.9-0ubuntu1 amd64 [installed,local]
libxaw7/now 2:1.0.13-1 amd64 [installed,local]
libxcb-dri2-0/now 1.14-2 amd64 [installed,local]
libxcb-dri3-0/now 1.14-2 amd64 [installed,local]
libxcb-glx0/now 1.14-2 amd64 [installed,local]
libxcb-present0/now 1.14-2 amd64 [installed,local]
libxcb-render0/now 1.14-2 amd64 [installed,local]
libxcb-shape0/now 1.14-2 amd64 [installed,local]
libxcb-shm0/now 1.14-2 amd64 [installed,local]
libxcb-sync1/now 1.14-2 amd64 [installed,local]
libxcb-xfixes0/now 1.14-2 amd64 [installed,local]
libxcb1-dev/now 1.14-2 amd64 [installed,local]
libxcb1/now 1.14-2 amd64 [installed,local]
libxcomposite1/now 1:0.4.5-1 amd64 [installed,local]
libxcursor1/now 1:1.2.0-2 amd64 [installed,local]
libxdamage1/now 1:1.1.5-2 amd64 [installed,local]
libxdmcp-dev/now 1:1.1.3-0ubuntu1 amd64 [installed,local]
libxdmcp6/now 1:1.1.3-0ubuntu1 amd64 [installed,local]
libxext-dev/now 2:1.3.4-0ubuntu1 amd64 [installed,local]
libxext6/now 2:1.3.4-0ubuntu1 amd64 [installed,local]
libxfixes3/now 1:5.0.3-2 amd64 [installed,local]
libxi6/now 2:1.7.10-0ubuntu1 amd64 [installed,local]
libxinerama1/now 2:1.1.4-2 amd64 [installed,local]
libxkbcommon0/now 0.10.0-1 amd64 [installed,local]
libxml2/now 2.9.10+dfsg-5ubuntu0.20.04.1 amd64 [installed,local]
libxmu6/now 2:1.1.3-0ubuntu1 amd64 [installed,local]
libxpm4/now 1:3.5.12-1 amd64 [installed,local]
libxrandr2/now 2:1.5.2-0ubuntu1 amd64 [installed,local]
libxrender1/now 1:0.9.10-1 amd64 [installed,local]
libxshmfence1/now 1.3-1 amd64 [installed,local]
libxslt1.1/now 1.1.34-4 amd64 [installed,local]
libxss1/now 1:1.2.3-1 amd64 [installed,local]
libxt6/now 1:1.1.5-1 amd64 [installed,local]
libxv1/now 2:1.0.11-1 amd64 [installed,local]
libxvidcore4/now 2:1.3.7-1 amd64 [installed,local]
libxxf86vm1/now 1:1.1.4-1build1 amd64 [installed,local]
libzmq5/now 4.3.2-2ubuntu1 amd64 [installed,local]
libzstd1/now 1.4.4+dfsg-3ubuntu0.1 amd64 [installed,local]
libzvbi-common/now 0.2.35-17 all [installed,local]
libzvbi0/now 0.2.35-17 amd64 [installed,local]
libzzip-0-13/now 0.13.62-3.2ubuntu1 amd64 [installed,local]
linux-libc-dev/now 5.4.0-97.110 amd64 [installed,local]
lmodern/now 2.004.5-6 all [installed,local]
locales/now 2.31-0ubuntu9.2 all [installed,local]
login/now 1:4.8.1-1ubuntu5.20.04.1 amd64 [installed,local]
logsave/now 1.45.5-2ubuntu1 amd64 [installed,local]
lsb-base/now 11.1.0ubuntu2 all [installed,local]
mawk/now 1.3.4.20200120-2 amd64 [installed,local]
mime-support/now 3.64ubuntu1 all [installed,local]
mount/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
nano-tiny/now 4.8-1ubuntu1 amd64 [installed,local]
ncurses-base/now 6.2-0ubuntu2 all [installed,local]
ncurses-bin/now 6.2-0ubuntu2 amd64 [installed,local]
netcat-openbsd/now 1.206-1ubuntu1 amd64 [installed,local]
netcat/now 1.206-1ubuntu1 all [installed,local]
ocl-icd-libopencl1/now 2.2.11-1ubuntu1 amd64 [installed,local]
openssh-client/now 1:8.2p1-4ubuntu0.4 amd64 [installed,local]
openssl/now 1.1.1f-1ubuntu2.10 amd64 [installed,local]
pandoc-data/now 2.5-3build2 all [installed,local]
pandoc/now 2.5-3build2 amd64 [installed,local]
passwd/now 1:4.8.1-1ubuntu5.20.04.1 amd64 [installed,local]
perl-base/now 5.30.0-9ubuntu0.2 amd64 [installed,local]
perl-modules-5.30/now 5.30.0-9ubuntu0.2 all [installed,local]
perl/now 5.30.0-9ubuntu0.2 amd64 [installed,local]
pfb2t1c2pfb/now 0.3-11 amd64 [installed,local]
poppler-data/now 0.4.9-2 all [installed,local]
preview-latex-style/now 11.91-2ubuntu2 all [installed,local]
procps/now 2:3.3.16-1ubuntu2.3 amd64 [installed,local]
python2-minimal/now 2.7.17-2ubuntu4 amd64 [installed,local]
python2.7-minimal/now 2.7.18-1~20.04.1 amd64 [installed,local]
python2.7/now 2.7.18-1~20.04.1 amd64 [installed,local]
python2/now 2.7.17-2ubuntu4 amd64 [installed,local]
python3-minimal/now 3.8.2-0ubuntu2 amd64 [installed,local]
python3.8-minimal/now 3.8.10-0ubuntu1~20.04.2 amd64 [installed,local]
python3.8/now 3.8.10-0ubuntu1~20.04.2 amd64 [installed,local]
python3/now 3.8.2-0ubuntu2 amd64 [installed,local]
readline-common/now 8.0-4 all [installed,local]
run-one/now 1.17-0ubuntu1 all [installed,local]
sed/now 4.7-1 amd64 [installed,local]
sensible-utils/now 0.0.12+nmu1 all [installed,local]
shared-mime-info/now 1.15-1 amd64 [installed,local]
sudo/now 1.8.31-1ubuntu1.2 amd64 [installed,local]
sysvinit-utils/now 2.96-2.1ubuntu1 amd64 [installed,local]
t1utils/now 1.41-3 amd64 [installed,local]
tar/now 1.30+dfsg-7ubuntu0.20.04.1 amd64 [installed,local]
teckit/now 2.5.8+ds2-5ubuntu2 amd64 [installed,local]
tex-common/now 6.13 all [installed,local]
texlive-base/now 2019.20200218-1 all [installed,local]
texlive-binaries/now 2019.20190605.51237-3build2 amd64 [installed,local]
texlive-fonts-recommended/now 2019.20200218-1 all [installed,local]
texlive-latex-base/now 2019.20200218-1 all [installed,local]
texlive-latex-extra/now 2019.202000218-1 all [installed,local]
texlive-latex-recommended/now 2019.20200218-1 all [installed,local]
texlive-pictures/now 2019.20200218-1 all [installed,local]
texlive-plain-generic/now 2019.202000218-1 all [installed,local]
texlive-xetex/now 2019.20200218-1 all [installed,local]
tini/now 0.18.0-1 amd64 [installed,local]
tipa/now 2:1.3-20 all [installed,local]
tzdata/now 2021e-0ubuntu0.20.04 all [installed,local]
ubuntu-keyring/now 2020.02.11.4 all [installed,local]
ubuntu-mono/now 19.04-0ubuntu3 all [installed,local]
ucf/now 3.0038+nmu1 all [installed,local]
unzip/now 6.0-25ubuntu1 amd64 [installed,local]
util-linux/now 2.34-0.1ubuntu9.1 amd64 [installed,local]
vim-common/now 2:8.1.2269-1ubuntu5.7 all [installed,local]
vim-tiny/now 2:8.1.2269-1ubuntu5.7 amd64 [installed,local]
wget/now 1.20.3-1ubuntu2 amd64 [installed,local]
x11-common/now 1:7.7+19ubuntu14 all [installed,local]
x11proto-core-dev/now 2019.2-1ubuntu1 all [installed,local]
x11proto-dev/now 2019.2-1ubuntu1 all [installed,local]
x11proto-xext-dev/now 2019.2-1ubuntu1 all [installed,local]
xdg-utils/now 1.1.3-2ubuntu1.20.04.2 all [installed,local]
xfonts-encodings/now 1:1.0.5-0ubuntu1 all [installed,local]
xfonts-utils/now 1:7.7+6 amd64 [installed,local]
xkb-data/now 2.29-2 all [installed,local]
xorg-sgml-doctools/now 1:1.11-1 all [installed,local]
xtrans-dev/now 1.4.0-1 all [installed,local]
xxd/now 2:8.1.2269-1ubuntu5.7 amd64 [installed,local]
zlib1g/now 1:1.2.11.dfsg-2ubuntu1.2 amd64 [installed,local]
```

## R Packages

```
R version 4.1.2 (2021-11-01) -- "Bird Hippie"
Copyright (C) 2021 The R Foundation for Statistical Computing
Platform: x86_64-conda-linux-gnu (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under the terms of the
GNU General Public License versions 2 or 3.
For more information about these matters see
https://www.gnu.org/licenses/.
```

```
> installed.packages(.Library)[, c(1,3)]
              Package         Version     
askpass       "askpass"       "1.1"       
assertthat    "assertthat"    "0.2.1"     
backports     "backports"     "1.4.1"     
base          "base"          "4.1.2"     
base64enc     "base64enc"     "0.1-3"     
bit           "bit"           "4.0.4"     
bit64         "bit64"         "4.0.5"     
bitops        "bitops"        "1.0-7"     
blob          "blob"          "1.2.2"     
brew          "brew"          "1.0-6"     
brio          "brio"          "1.1.3"     
broom         "broom"         "0.7.12"    
bslib         "bslib"         "0.3.1"     
cachem        "cachem"        "1.0.6"     
callr         "callr"         "3.7.0"     
caret         "caret"         "6.0-90"    
cellranger    "cellranger"    "1.1.0"     
class         "class"         "7.3-20"    
cli           "cli"           "3.1.1"     
clipr         "clipr"         "0.7.1"     
codetools     "codetools"     "0.2-18"    
colorspace    "colorspace"    "2.0-2"     
commonmark    "commonmark"    "1.7"       
compiler      "compiler"      "4.1.2"     
conflicted    "conflicted"    "1.1.0"     
covr          "covr"          "3.5.1"     
cpp11         "cpp11"         "0.4.2"     
crayon        "crayon"        "1.4.2"     
credentials   "credentials"   "1.3.2"     
crosstalk     "crosstalk"     "1.2.0"     
curl          "curl"          "4.3.2"     
data.table    "data.table"    "1.14.2"    
datasets      "datasets"      "4.1.2"     
DBI           "DBI"           "1.1.2"     
dbplyr        "dbplyr"        "2.1.1"     
desc          "desc"          "1.4.0"     
devtools      "devtools"      "2.4.3"     
dials         "dials"         "0.1.0"     
DiceDesign    "DiceDesign"    "1.9"       
diffobj       "diffobj"       "0.3.5"     
digest        "digest"        "0.6.29"    
dplyr         "dplyr"         "1.0.7"     
DT            "DT"            "0.20"      
dtplyr        "dtplyr"        "1.2.1"     
e1071         "e1071"         "1.7-9"     
ellipsis      "ellipsis"      "0.3.2"     
evaluate      "evaluate"      "0.14"      
fansi         "fansi"         "1.0.2"     
farver        "farver"        "2.1.0"     
fastmap       "fastmap"       "1.1.0"     
fontawesome   "fontawesome"   "0.2.2"     
forcats       "forcats"       "0.5.1"     
foreach       "foreach"       "1.5.2"     
forecast      "forecast"      "8.16"      
fracdiff      "fracdiff"      "1.5-1"     
fs            "fs"            "1.5.2"     
furrr         "furrr"         "0.2.3"     
future        "future"        "1.23.0"    
future.apply  "future.apply"  "1.8.1"     
gargle        "gargle"        "1.2.0"     
generics      "generics"      "0.1.2"     
gert          "gert"          "1.5.0"     
ggplot2       "ggplot2"       "3.3.5"     
gh            "gh"            "1.3.0"     
git2r         "git2r"         "0.29.0"    
gitcreds      "gitcreds"      "0.1.1"     
globals       "globals"       "0.14.0"    
glue          "glue"          "1.6.1"     
googledrive   "googledrive"   "2.0.0"     
googlesheets4 "googlesheets4" "1.0.0"     
gower         "gower"         "1.0.0"     
GPfit         "GPfit"         "1.0-8"     
graphics      "graphics"      "4.1.2"     
grDevices     "grDevices"     "4.1.2"     
grid          "grid"          "4.1.2"     
gtable        "gtable"        "0.3.0"     
hardhat       "hardhat"       "0.2.0"     
haven         "haven"         "2.4.3"     
hexbin        "hexbin"        "1.28.2"    
highr         "highr"         "0.9"       
hms           "hms"           "1.1.1"     
htmltools     "htmltools"     "0.5.2"     
htmlwidgets   "htmlwidgets"   "1.5.4"     
httpuv        "httpuv"        "1.6.5"     
httr          "httr"          "1.4.2"     
ids           "ids"           "1.0.1"     
infer         "infer"         "1.0.0"     
ini           "ini"           "0.3.1"     
ipred         "ipred"         "0.9-12"    
IRdisplay     "IRdisplay"     "1.1"       
IRkernel      "IRkernel"      "1.3"       
isoband       "isoband"       "0.2.5"     
iterators     "iterators"     "1.0.13"    
jquerylib     "jquerylib"     "0.1.4"     
jsonlite      "jsonlite"      "1.7.3"     
KernSmooth    "KernSmooth"    "2.23-20"   
knitr         "knitr"         "1.37"      
labeling      "labeling"      "0.4.2"     
later         "later"         "1.2.0"     
lattice       "lattice"       "0.20-45"   
lava          "lava"          "1.6.10"    
lazyeval      "lazyeval"      "0.2.2"     
lhs           "lhs"           "1.1.3"     
lifecycle     "lifecycle"     "1.0.1"     
listenv       "listenv"       "0.8.0"     
lmtest        "lmtest"        "0.9-39"    
lubridate     "lubridate"     "1.8.0"     
magrittr      "magrittr"      "2.0.2"     
MASS          "MASS"          "7.3-55"    
Matrix        "Matrix"        "1.4-0"     
memoise       "memoise"       "2.0.1"     
methods       "methods"       "4.1.2"     
mgcv          "mgcv"          "1.8-38"    
mime          "mime"          "0.12"      
modeldata     "modeldata"     "0.1.1"     
ModelMetrics  "ModelMetrics"  "1.2.2.2"   
modelr        "modelr"        "0.1.8"     
munsell       "munsell"       "0.5.0"     
nlme          "nlme"          "3.1-155"   
nnet          "nnet"          "7.3-17"    
numDeriv      "numDeriv"      "2016.8-1.1"
nycflights13  "nycflights13"  "1.0.2"     
openssl       "openssl"       "1.4.6"     
parallel      "parallel"      "4.1.2"     
parallelly    "parallelly"    "1.30.0"    
parsnip       "parsnip"       "0.1.7"     
patchwork     "patchwork"     "1.1.1"     
pbdZMQ        "pbdZMQ"        "0.3-6"     
pillar        "pillar"        "1.7.0"     
pkgbuild      "pkgbuild"      "1.3.1"     
pkgconfig     "pkgconfig"     "2.0.3"     
pkgload       "pkgload"       "1.2.4"     
plogr         "plogr"         "0.2.0"     
plyr          "plyr"          "1.8.6"     
praise        "praise"        "1.0.0"     
prettyunits   "prettyunits"   "1.1.1"     
pROC          "pROC"          "1.18.0"    
processx      "processx"      "3.5.2"     
prodlim       "prodlim"       "2019.11.13"
progress      "progress"      "1.2.2"     
progressr     "progressr"     "0.10.0"    
promises      "promises"      "1.2.0.1"   
proxy         "proxy"         "0.4-26"    
ps            "ps"            "1.6.0"     
purrr         "purrr"         "0.3.4"     
quadprog      "quadprog"      "1.5-8"     
quantmod      "quantmod"      "0.4.18"    
R6            "R6"            "2.5.1"     
randomForest  "randomForest"  "4.6-14"    
rappdirs      "rappdirs"      "0.3.3"     
rcmdcheck     "rcmdcheck"     "1.4.0"     
RColorBrewer  "RColorBrewer"  "1.1-2"     
Rcpp          "Rcpp"          "1.0.8"     
RcppArmadillo "RcppArmadillo" "0.10.8.1.0"
RCurl         "RCurl"         "1.98-1.5"  
readr         "readr"         "2.1.2"     
readxl        "readxl"        "1.3.1"     
recipes       "recipes"       "0.1.17"    
rematch       "rematch"       "1.0.1"     
rematch2      "rematch2"      "2.1.2"     
remotes       "remotes"       "2.4.2"     
repr          "repr"          "1.1.4"     
reprex        "reprex"        "2.0.1"     
reshape2      "reshape2"      "1.4.4"     
rex           "rex"           "1.2.1"     
rlang         "rlang"         "0.4.12"    
rmarkdown     "rmarkdown"     "2.11"      
RODBC         "RODBC"         "1.3-19"    
roxygen2      "roxygen2"      "7.1.2"     
rpart         "rpart"         "4.1.16"    
rprojroot     "rprojroot"     "2.0.2"     
rsample       "rsample"       "0.1.1"     
RSQLite       "RSQLite"       "2.2.8"     
rstudioapi    "rstudioapi"    "0.13"      
rversions     "rversions"     "2.1.1"     
rvest         "rvest"         "1.0.2"     
sass          "sass"          "0.4.0"     
scales        "scales"        "1.1.1"     
selectr       "selectr"       "0.4-2"     
sessioninfo   "sessioninfo"   "1.2.2"     
shiny         "shiny"         "1.7.1"     
slider        "slider"        "0.2.2"     
sourcetools   "sourcetools"   "0.1.7"     
splines       "splines"       "4.1.2"     
SQUAREM       "SQUAREM"       "2021.1"    
stats         "stats"         "4.1.2"     
stats4        "stats4"        "4.1.2"     
stringi       "stringi"       "1.7.6"     
stringr       "stringr"       "1.4.0"     
survival      "survival"      "3.2-13"    
sys           "sys"           "3.4"       
tcltk         "tcltk"         "4.1.2"     
testthat      "testthat"      "3.1.2"     
tibble        "tibble"        "3.1.6"     
tidymodels    "tidymodels"    "0.1.4"     
tidyr         "tidyr"         "1.2.0"     
tidyselect    "tidyselect"    "1.1.1"     
tidyverse     "tidyverse"     "1.3.1"     
timeDate      "timeDate"      "3043.102"  
tinytex       "tinytex"       "0.36"      
tools         "tools"         "4.1.2"     
tseries       "tseries"       "0.10-49"   
TTR           "TTR"           "0.24.3"    
tune          "tune"          "0.1.6"     
tzdb          "tzdb"          "0.2.0"     
urca          "urca"          "1.3-0"     
usethis       "usethis"       "2.1.5"     
utf8          "utf8"          "1.2.2"     
utils         "utils"         "4.1.2"     
uuid          "uuid"          "1.0-3"     
vctrs         "vctrs"         "0.3.8"     
viridisLite   "viridisLite"   "0.4.0"     
vroom         "vroom"         "1.5.7"     
waldo         "waldo"         "0.3.1"     
warp          "warp"          "0.2.0"     
whisker       "whisker"       "0.4"       
withr         "withr"         "2.4.3"     
workflows     "workflows"     "0.2.4"     
workflowsets  "workflowsets"  "0.1.0"     
xfun          "xfun"          "0.29"      
xml2          "xml2"          "1.3.3"     
xopen         "xopen"         "1.0.0"     
xtable        "xtable"        "1.8-4"     
xts           "xts"           "0.12.1"    
yaml          "yaml"          "2.2.2"     
yardstick     "yardstick"     "0.0.9"     
zip           "zip"           "2.2.0"     
zoo           "zoo"           "1.8-9"     
> 
>
```

## Julia Packages

```
Julia Version 1.7.1
Commit ac5cc99908 (2021-12-22 19:35 UTC)
Platform Info:
  OS: Linux (x86_64-pc-linux-gnu)
  CPU: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz
  WORD_SIZE: 64
  LIBM: libopenlibm
  LLVM: libLLVM-12.0.1 (ORCJIT, icelake-server)
Environment:
  JULIA_DEPOT_PATH = /opt/julia
  JULIA_PKGDIR = /opt/julia
  JULIA_VERSION = 1.7.1
nothing
```

```
      Status `/opt/julia/environments/v1.7/Project.toml`
  [f67ccb44] HDF5 v0.16.1
  [7073ff75] IJulia v1.23.2
nothing
```
