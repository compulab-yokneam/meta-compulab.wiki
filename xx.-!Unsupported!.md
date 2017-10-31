# meta-compulab

is a set of recipes and configuration files for `Yocto Build Environmet` that allows to create 
`CompuLab Yocto Images`

* Supported Yocto NXP Releases: `imx-morty`
* Supported CompuLab Machines: `cm-fx6-evk, cl-som-imx6`

## Prepare Build Machine
* Make sure that one of supported Linux distributions is in use: [Linux Distributions List](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#the-linux-distro)
* Install all required packages: [Packages List](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#packages)
* Refer to [Yocto Project Quick Start](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html) for details.

## Prepare BSP Environment
### Select the required NXP branch: `imx-morty`
<pre>
$: export IMX_BRANCH=imx-4.1-krogoth
</pre>

### Download the NXP BSP source:
<pre>
$: repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b ${IMX_BRANCH}
$: repo sync
</pre>

### Clone `meta-compulab` and `meta-compulab-dev` layers:
<pre>
$: git clone -b devel https://github.com/compulab-yokneam/meta-compulab sources/meta-compulab
$: git clone -b devel https://github.com/compulab-yokneam/meta-compulab-dev sources/meta-compulab-dev
</pre>

## Build Procedure
### Select the required machine: `cm-fx6-evk/cl-som-imx6`
<pre>
$: export MACHINE=cm-fx6-evk
or
$: export MACHINE=cl-som-imx6
</pre>
### Select the required distro: `x11/fb/xwayland/wayland`
<pre>
$: export DISTRO=fsl-imx-x11
or
$: export DISTRO=fsl-imx-fb
or
$: export DISTRO=fsl-imx-xwayland
or
$: export DISTRO=fsl-imx-wayland
</pre>

### Create Build Environment
* Issue `NXP` Setup Script
<pre>
$: source fsl-setup-release.sh -b build-${MACHINE}-${DISTRO}
</pre>

* Issue `CompuLab` Setup Script
<pre>
$: source ../sources/meta-compulab/bb-tools/setup-compulab-env
</pre>

### Build Instruction
Select the required image: `fsl-image-gui/fsl-image-qt5/compulab-eval-image`
<pre>
$: export IMAGE=fsl-image-gui
or
$: export IMAGE=fsl-image-qt5
or
$: export IMAGE=compulab-eval-image
</pre>

#### Build Yocto image
<pre>
$: bitbake ${IMAGE}
</pre>

#### Build kernel only
<pre>
$: bitbake linux-compulab
</pre>

#### Build U-Boot only
<pre>
$: bitbake u-boot-compulab
</pre>