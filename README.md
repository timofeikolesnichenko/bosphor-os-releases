# Bosphor AI OS — test releases

An experimental operating system for AI agents: the Asterinas kernel, a bus that checks what agents do, an orchestrator and a desktop.

![Desktop](desktop.png)

**This is a test version for a virtual machine.** It has never been started on a real computer. Do not install it on one, and keep nothing important in it: everything is in memory and is gone after power off.

## Download

From [Releases](https://github.com/timofeikolesnichenko/bosphor-os-releases/releases):

- `bosphor-os-x86_64.iso` — the system
- `SHA256SUMS` — check the download: `sha256sum -c --ignore-missing SHA256SUMS`
- `bosphor-os-sources.tar` — sources of the open source parts. You do not need it to run the system

## Run

On Ubuntu 24.04, or in WSL2 with Ubuntu 24.04 on Windows 11. It needs KVM.

```bash
sudo apt install qemu-system-x86 qemu-system-gui ovmf
sudo qemu-system-x86_64 -machine q35 -accel kvm -cpu host -m 2G -smp 4 -bios /usr/share/ovmf/OVMF.fd -vga std -cdrom bosphor-os-x86_64.iso -netdev user,id=n0 -device virtio-net-pci,netdev=n0,disable-legacy=on
```

- A click into the window gives the mouse to the system, `Ctrl+Alt+G` takes it back.
- `Ctrl+Esc` opens the menu. Power off is there too.
- The entry "Self-test" of the boot menu runs all checks and powers off.

VirtualBox, VMware and Hyper-V are not tested.

## License

The kernel is MPL-2.0; the other open source parts have their own licenses. The programs of Bosphor AI OS are free of charge to download and run, their source is not public. See [NOTICE](NOTICE).
