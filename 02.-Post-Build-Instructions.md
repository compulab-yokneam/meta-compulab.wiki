# Post build instructions

## How to Deploy:
This chapter shows how to deploy different sdcard images.<br>
> Let's assume that the sdcard device file is *`/dev/sdg`*

Issue one of these commands depends on a created image format:
* for `sdcard.xz` image issue:
<pre>
$: xz -dc tmp/deploy/images/${MACHINE}/${IMAGE}-${MACHINE}.sdcard.xz | sudo dd of=/dev/sdg
</pre>

* for `sdcard.bz2` image issue:
<pre>
$: bzip2 -dc tmp/deploy/images/${MACHINE}/${IMAGE}-${MACHINE}.sdcard.bz2 | sudo dd of=/dev/sdg
</pre>

* for `sdcard` image issue:
<pre>
$: sudo dd if=tmp/deploy/images/${MACHINE}/${IMAGE}-${MACHINE}.sdcard of=/dev/sdg
</pre>

## How to Evaluate:
* Insert the sd-card into the SB-FX6 P6 slot
* Power up the device
* Stop in U-Boot
Issue:
<pre>
# env default -a
# savenv
# reset
</pre>
* Let the device boot up
* Evaluate this Yocto Release