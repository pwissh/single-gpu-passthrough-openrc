# Single GPU Passthrough Scripts For OpenRC

A batch of scripts made specifically so people who use a single GPU in their Linux computer can pass their GPU to the virtual machine they're running. It's aiming to do what already existing scripts for SystemD does with OpenRC instead. I'm a Gentoo user so this scripts were made for my desktop computer running Gentoo combined with RedHat Virt-Manager, but I tried to make it as universal as I could manage.

### What is Single GPU Passthrough?

To explain it briefly "GPU passthrough" is when you pass a graphics card you have in your computer to the QEMU virtual machine you're running, in return gaining the ability to do 3D acceleration, higher graphical performance for the virtual machine and basically the ability to do anything you could do with a graphics card inside the virtual machine. You would typically need a secondary graphics card for this since if anything from the Host machine is using the passed graphics card (which is basically every graphical program/environment open or your compositor) the system can't load the GPU off of the Host machine, failing in the process.

Single GPU passthough is exactly that, but it's using these scripts to do these things in order: 
1. Detect with the qemu hook that the virtual machine you told it to watch for has started. 
2. Stop and kill every graphical process that's using the graphics card at that moment.
3. Unload the graphics card from the system.
4. Bind it to the virtual machine you started.

In the end by passing your monitor(s), a keyboard, a mouse and any sound device to QEMU; you can successfully use the virtual machine you have created like you are dual-booting. After you turn the virtual machine off, it will:
1. Run the teardown script after the virtual machine releases your graphics card.
2. Load the graphics card with it's kernel modules back into the system.
3. Restart your display-manager init so you can log in back to your own system.

This approach is not that different from dual-booting itself apart from the fact that it's virtualized. If you would think you'd prefer this approach over dual-booting, you can give it a shot. **But make sure to do additional research for GPU Passthrough and Single GPU Passthrough as to how they work and what preperations you need to do on top of these scripts before attempting it! As of now this project does NOT have a wiki to follow alongside with it's installation! Be cautious!**

### Some Additional Information

As of the making of this README, this setup has only been tested in this system:
```
Distro: Gentoo Linux x64
Kernel: Linux-7.0.3
GPU: NVIDIA GeForce RTX 3060 12GB
CPU: AMD Ryzen 5 5600X 6-Core 2-Threads
Compositor: Wayland
Window Manager: Hyprland
Virt-Manager: v5.1.0
Virsh: Compiled against library: libvirt 12.0.0, Using library: libvirt 12.0.0, Using API: QEMU 12.0.0, Running hypervisor: QEMU 10.2.2
```
```
/etc/libvirt/qemu.conf:
user = "yourusername"
group = "yourgroupofchoice or yourusername"
```
I tried including AMD GPU support by trying to add their respective kernel modules in the vfio-startup and vfio-teardown scripts, but I don't own an AMD card to try if they work or not. If you have the problems with an AMD GPU and you don't know the fix, I can't help you. If you own an AMD card and have the technical knowledge to help this project, I would love to accept your pull request!

### Installation

These are the exact placements the scripts expect you to have for each file:

```
/usr/local/bin/vfio-startup
/usr/local/bin/vfio-teardown
/usr/local/bin/libvirt-nosleep
/etc/libvirt/hooks/qemu
```

make sure to `chmod +x` them all so that each and every one of them are executable after you copy them to their respective places.
