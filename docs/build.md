### Building the image

```
openbmc_git="/home/adner/downloads/git/openbmc"
openbmc_meta="/home/adner/projects/meta-rd450x"
openbmc_build="$openbmc_git/build/rd450x"
export TEMPLATECONF="$openbmc_meta/conf/templates/default"

source "$openbmc_git/oe-init-build-env" "$openbmc_build" && \
bitbake --no-setscene obmc-phosphor-image
```