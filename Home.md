Welcome to the bitvisor-kconfig wiki!

### How to use mconf
currently, there is no implementation of mconf. Use linux mconf.
```
# cd bitvisor-kconfig
# $(path_to_linux_kernel)/scripts/kconfig/mconf ./Kconfig
```
Don't use a busybox mconf. I tried to use the mconf but doesn't work well.

