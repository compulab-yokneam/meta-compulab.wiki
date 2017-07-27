# meta-compulab 

Supported CompuLab Machines: `cm-fx6-evk, cl-som-imx6ul, cl-som-imx7, cl-som-imx6`

## How To
### Prepare Build Machine
* Make sure that one of supported Linux distributions is in use: [Linux Distributions List](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#the-linux-distro)

* Install all required packages: [Packages List](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#packages)

* Refer to [Yocto Project Quick Start](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html) for details.

### Prepare BSP Environment
#### Select an available NXP branch: `imx-4.1-krogoth/imx-morty`
<pre>
$: export IMX_BRANCH=imx-4.1-krogoth
or
$: export IMX_BRANCH=imx-morty
</pre>

#### Download the NXP BSP source:
<pre>
$: repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b ${IMX_BRANCH}
$: repo sync
</pre>

#### Clone `meta-compulab` layer:
<pre>
$: git clone -b devel https://github.com/compulab-yokneam/meta-compulab sources/meta-compulab
</pre>

#### `imx-4.1-krogoth` fixes
NOTE: These fixes must be applied `only` if the build ran into them

* `chromium gcc-6`
<pre>
$: git -C sources/meta-browser checkout 393d2aa15da21ffa532c3cd77d8cb91de997cd31
</pre>

* `lzop gcc-6`
<pre>
$: git -C sources/meta-compulab cherry-pick 8ede5fef9575246480af94808d1f60658aaff6a3
</pre>

* `No real function for mknod`
<pre>
$: git -C sources/meta-compulab cherry-pick d44a09a8be848a56c7670c4b416382b41e2542d3
</pre>

* `mesa fetch issue`
<pre>
$: git -C sources/meta-compulab cherry-pick a999f3c92d8613f5f6c585bf729c46f101beae3f
</pre>

* `mozjs fetch issue`
<pre>
$: git -C sources/meta-compulab cherry-pick 2087d68cdfe29a0346f20952808145f818730fdb
</pre>

### Build Procedure
#### Select an available machine: `cm-fx6-evk/cl-som-imx6ul/cl-som-imx7/cl-som-imx6`
<pre>
$: export MACHINE=cm-fx6-evk
or
$: export MACHINE=cl-som-imx6ul
or
$: export MACHINE=cl-som-imx7
or
$: export MACHINE=cl-som-imx6
</pre>
#### Select an available distro: `x11/fb/xwayland/wayland`
<pre>
$: export DISTRO=fsl-imx-x11
or
$: export DISTRO=fsl-imx-fb
or
$: export DISTRO=fsl-imx-xwayland
or
$: export DISTRO=fsl-imx-wayland
</pre>

#### Create Build Environment
* Issue `NXP` Setup Script
<pre>
$: source fsl-setup-release.sh -b build-${MACHINE}-${DISTRO}
</pre>

* Issue `CompuLab` Setup Script
<pre>
$: source ../sources/meta-compulab/bb-tools/setup-compulab-env
</pre>

#### Build Instruction
##### Select an available image: `fsl-image-gui/fsl-image-qt5/compulab-eval-image/compulab-eval-image-xfce`
<pre>
$: export IMAGE=fsl-image-gui
or
$: export IMAGE=fsl-image-qt5
or
$: export IMAGE=compulab-eval-image
or
$: export IMAGE=compulab-eval-image-xfce
</pre>

##### Build Evaluation Image
<pre>
$: bitbake ${IMAGE}
</pre>

##### Build kernel only
<pre>
$: bitbake linux-compulab
</pre>

##### Build U-Boot only
<pre>
$: bitbake u-boot-compulab
</pre>

## [Post Build Instructions](https://github.com/compulab-yokneam/Documentation/tree/master/common/post-build#post-build-instructions)
