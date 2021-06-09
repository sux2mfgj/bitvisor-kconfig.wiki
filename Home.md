Welcome to the bitvisor-kconfig wiki!

### How to generate .config using mconf
currently, there is no implementation of mconf for bitvisor. Use a linux mconf.
```
# cd bitvisor-kconfig
# $(path_to_linux_kernel)/scripts/kconfig/mconf ./Kconfig
```
The mconf generates `.config` at bitvisor-kconfig/.config

Don't use a busybox mconf. I tried to use the mconf but doesn't work well.

