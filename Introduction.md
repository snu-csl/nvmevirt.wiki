
# NVMeVirt

NVMeVirt is a storage emulator facilitating software-defined NVMe devices. It is implement as a Linux kernel module providing the system with a virtual NVMe device of various kinds. The device is emulated at the PCI layer, presenting a native NVMe device to the entire system. Currently, NVMeVirt supports conventional SSDs, NVM SSDs, ZNS SSDs, and key-value SSDs. 

<!--
# Why NVMeVirt?



The virtual NVMeVirt device is emulated at the PCI layer, presenting a native 




Thus, NVMeVirt has the
capability not only to function as a standard storage device,
but also to be utilized in advanced storage configurations,
such as the NVMe-oF target offloading, kernel bypassing,
and PCI peer-to-peer communication. In addition, this level
of emulation allows developers to modify the NVMe interface layer easily, making it possible to explore various design
spaces over NVMe and to support new device types. Unlike other emulators with similar goals, NVMeVirt does not
rely on the virtualization technology, allowing comprehensive
communication models at a consistently low overhead. The
performance of these devices can be controlled with several
performance knobs, making the virtual device perform close
to real devices. Hence, NVMeVirt opens up a new opportunity for co-designing highly intelligent storage devices over
the NVMe interface and stimulates the invention of a novel
storage device architecture.
-->