# K-One Manager

Root manager for phones with a GKI kernel (Android 12 to 17, Linux 5.10 to 6.18), and for Linux 7.3 and 7.4.

This is a fork of [KowSU](https://github.com/KOWX712/KernelSU), which is a fork of [KernelSU](https://github.com/tiann/KernelSU). Nearly all of
the work is theirs. What is different here:

- its own name, package (`io.github.kazethelight.kone`) and signing key, and a kernel module that accepts only that key
- modules for Linux 7.3 and 7.4 are inside the app, next to those for all GKI kernels that KowSU supports
- **Install** finds the right module by itself, also on 7.3 and 7.4, whatever the kernel is called

One module cannot fit every kernel, so each kernel line has its own. Linux 7.3 and 7.4 have no stable interface for modules yet: those two are
built from and tested with K-One-Kernel 7.3.11 and 7.4.0 for the POCO X8 Pro (klee). On another 7.x kernel they may not boot, and the app says so.

Get it from [Releases](https://github.com/KazeTheLight/K-One-Manager/releases).

## Install

The app only gets root from its own module. Use it on your own phone with an unlocked bootloader.

1. Install the APK and choose **Install**, **Select a file and patch**, with the **original** `init_boot.img` of the ROM on the phone.
2. Flash the patched image to `init_boot`.
3. Keep the original `init_boot.img`. Flashing it back removes root and ends a boot loop.

When the phone gets another kernel line, `init_boot` has to match again.

## Build

Every push to `k-one` builds and tests everything and publishes a release: `.github/workflows/k-one.yml`. The upstream documentation is
in [docs/README.md](docs/README.md).

## License

As upstream: `kernel/` is GPL-2.0-only, everything else GPL-3.0-or-later.
