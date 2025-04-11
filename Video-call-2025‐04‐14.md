A few ideas of what we can discuss during our first meeting:

* Should LinuxBoot always refer to the idea? Then what should we do with the LF project and linuxboot build system? (PM)

---

* How can a LinuxBoot project maintain the kernel configuration? (PM)
  * Not all architectures have a tinyconfig
  * LB also has unique configuration requirements
  * The aarch64 default config is huge
* kexec hardware state issues are terrible to debug and there doesn't appear to be documentation (PM)
* Can devicetree a generic hardware description or is tied to a specific kernel (fork) and version? For example, can it be stored with the boot loader. (PM)
  * Let's look at some git logs for the DTs in U-Boot and Linux to get an idea. (DM)