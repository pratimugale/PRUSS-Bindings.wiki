# PRU User Space API

```cpp
#include <iostream>
using namespace std;

int main(){
    PRUSS& p = new PRUSS();
}
```

This is a Google Summer of Code 2019 project under [BeagleBoard.org](https://summerofcode.withgoogle.com/organizations/6043674239041536/) aimed at providing:
1. An API for different programming languages to load/unload firmware, start/stop the PRUs and communicate with them from the Linux User Space using the RemoteProc, RPMsg drivers.
2. Sample PRU firmware and User Space software to demonstrate the use of the project.

## Project Details: 
Code: [https://www.github.com/pratimugale/PRUSS-Bindings](https://www.github.com/pratimugale/PRUSS-Bindings)<br>
Mentors: Kumar Abhishek, Zubeen Tolani(ZeekHuge), Patryk Mężydło.<br>
GSoC Project Page: [https://summerofcode.withgoogle.com/projects/#5163407328673792](https://summerofcode.withgoogle.com/projects/#5163407328673792)<br>
Introduction Video explaining about the project: [https://www.youtube.com/watch?v=3Z2PxDIoCpE](https://www.youtube.com/watch?v=3Z2PxDIoCpE)<br>
Final Video: TBA<br>

<!--- <a href="https://www.youtube.com/watch?v=3Z2PxDIoCpE
" target="_blank"><img src="http://img.youtube.com/vi/3Z2PxDIoCpE/0.jpg" 
alt="Intro Video" width="240" height="180" border="0" /></a> -->

## Brief overview of PRU-ICSS
<!--- ![PRU_ICSS_1](https://github.com/pratimugale/pratimugale.github.io/blob/master/_posts/PRU-ICSS_1)
<br> -->
Starting with the PRU, a Programmable Real-Time Unit (PRU) is a low-latency microcontroller subsystem present on BeagleBoard devices, which provides real-time processing capability lacking in Linux. PRUs are part of the PRU-ICSS, “Industrial Communications SubSystem”. They are free from running	on an operating system, and thus can be dedicated to a single function. <br>
The PRU cores were created to be non-pipelined, single-cycle execution engines. This means that all instructions (except for memory reads and writes) complete in a single cycle. Since there is no pipeline, the PRU cores are completely deterministic: the PRU cores will not rearrange instructions during
execution. <br>
The PRU-ICSS can also read from or write to external pins in a single cycle using a PRU
core register (R30). With a PRU core running at 200 MHz, this means that an external signal change can be
detected in as little as 5 nanoseconds. This also means that the PRU can toggle external pins with as fast as 5 nanoseconds.

![PRU-ICSS](https://github.com/pratimugale/pratimugale.github.io/blob/master/_posts/PRU_ICSS_block_diag.png)
<!--- ![PRU_ICSS_2](https://github.com/pratimugale/pratimugale.github.io/blob/master/_posts/PRU_ICSS2.png)<br> -->
PRU0 and PRU1 can talk to each other through their shared data memory space.  0x0000_0000 through 0x0000_1fff (8 KB) is the PRU Data RAM0 and 0x0000_2000 through 0x0000_3fff is the PRU Data RAM1 memory.<br>
Data RAM0 is intended to be the primary data memory for PRU0, as is Data RAM1 for PRU1. However, both PRU cores can access Data RAM0 and Data RAM1 to pass information between PRUs. Each PRU core accesses their intended Data RAM at address 0x0000_0000 and the other Data RAM at address 0x0000_2000.<br>
PRU0 and PRU1 also have a shared data memory (PRU SRAM) at 0x0001_0000 through 0x0001_2fff (12 KB).<br>
PRU0 and PRU1 have 8 KB of instruction memory, where executable code should be located.<br>

The PRU does not support asynchronous interrupts as they introduce jitter in execution time and
generally reduce determinism. 

The PRUSS INTC supports up to 64 system interrupts from different peripherals and PRUs to be mapped to 10 channels inside the INTC. Interrupts from these 10 channels are further mapped to 10 Host Interrupts.


## How to develop firmware for the PRU

Although not required while using this project, before creating general purpose PRU firmware, one must understand the basics of how the RemoteProc and RPMsg frameworks work. 

### RemoteProc
The RemoteProc Linux driver is responsible for taking the PRU firmware from the Linux filesystem, parsing it for any resources that it must provide for the PRU (for example, interrupts or shared memory), loading the firmware into PRU instruction memory and data memory, and then start running the PRUs and stop them as required.

The resource table is necessary for the RemoteProc driver to work, even if it is empty.

### RPMsg
User applications can require communication between the PRUs and the Arm core. Linux provides a
method for this communication called RemoteProc Messaging (RPMsg). RPMsg fits into the RemoteProc
framework. (CONTINUE ADD)

### Now writing the firmware for PRU
PRU firmware can be written using C code or assembly language. C code is more approachable to new users, but it
may not get the absolute best performance achievable. This is because the number of PRU clock cycles that will be used is unpredictable while using C. While using assembly, we are sure that every instruction will take exactly 5ns i.e. 1 PRU cycle to execute (except memory access).<br>
Inline assembly code can be used while running the C firmware. Otherwise, a whole different 
R3.w2, which is a special register used by the compiler.
The recommendation is to use C code in your firmware, and then see how well the provided C compiler optimizes the code by looking into the generated .asm file. 

To check exactly how many clock cycles are being used for a particular task, the PRU can be run in the single_step mode by echoing into `/sys/kernel/debug/remoteproc/remoteproc1` and `/sys/kernel/debug/remoteproc/remoteproc2` 
```
debian@beaglebone:/sys/kernel/debug/remoteproc/remoteproc1$ echo 1 | sudo tee single_step
``` 
This functionality is also present in the [PRUSS-Bindings](https://github.com/pratimugale/PRUSS-Bindings/blob/33fb89474b3c4fd708413a0bb2bd835e599d6ed7/prussd/prussd.py#L45).

**Note**: The entry `remoteproc0` in `/sys/kernel/debug/remoteproc/` relates to the Wakeup M3 (CM3) remoteproc driver that helps with low power tasks on the Cortex M3 co-processor in the AM33xx family of devices-it has no role in controlling the PRU-ICSS.


## About the project and how it simplifies things
Although the PRUs are extremely useful for offloading deterministic tasks, using these processors has quite a learning curve.
![cpp-bindings-uml](https://github.com/pratimugale/pratimugale.github.io/blob/master/_posts/cpp-bindings-uml.jpg)<br>
An example of how the API can be used to accurately control stepper motors:<br>
Code: [https://github.com/pratimugale/PRUSS-Bindings/tree/master/examples/firmware_examples/example7-stepper-control](https://github.com/pratimugale/PRUSS-Bindings/tree/master/examples/firmware_examples/example7-stepper-control)
![https://github.com/pratimugale/pratimugale.github.io/blob/master/_posts/stepper_driver-uml.jpg](https://github.com/pratimugale/pratimugale.github.io/blob/master/_posts/stepper_driver-uml.jpg)

## Installing and Using the API

There are two ways for installation:-
1. Download the packaged .deb file from [here](https://github.com/pratimugale/pratimugale.github.io/raw/master/assets/pruapi_0.9-1_armhf.deb "pruapi_0.9-1_armhf.deb").<br>
   Run `dpkg -i pruapi_0.9-1_armhf.deb`
2. 1. Clone this repository: <br>
      `git clone https://github.com/pratimugale/PRUSS-Bindings`
   2. Run the install script<br>
      `cd PRUSS-Bindings/`<br>
      `bash install.sh`
   3. The API is now ready to use, run any specific example from `PRUSS-Bindings/examples/firmware_examples/` by `cd`'ing into the directory and running `make`. The Makefile will compile the PRU-firmwares, load them on to the PRU(using /lib/firmware), compile the userspace program and execute it. 

<!--- <a href="https://github.com/pratimugale/pratimugale.github.io/raw/master/assets/pruapi_0.9-1_armhf.deb" target="_blank">Download</a> -->

## Work Done
* Implemented a `pruss_api` loadable kernel module that creates character device files of the form `pruss_api_pruN` specific for using with this project: [https://github.com/pratimugale/PRUSS-Bindings/blob/master/drivers/pruss_api.c](https://github.com/pratimugale/PRUSS-Bindings/blob/master/drivers/pruss_api.c)

## Development and Future Plan
To develop, knowledge of prussd.py is needed.

## Conclusion and Acknowledgement
The project was indeed challenging for me and gave me a great opportunity to learn about the BeagleBoard platform and it's intricacies. I also had a chance to better understand various parts of Linux kernel.

I think that main goals that were behind this project were met, but there are still areas for improvement. I think that user API could have richer functionality, and better examples could be provided for the project.

I will continue to support this project in the future, take care of any bugs and issues and will continue implementing additional features if required.

## Additional Details
* Project Proposal: [https://elinux.org/BeagleBoard/GSoC/2019Proposal/PRUUserSpaceAPI-PratimUgale](https://elinux.org/BeagleBoard/GSoC/2019Proposal/PRUUserSpaceAPI-PratimUgale)
* Weekly Progress Report: [https://groups.google.com/forum/#!topic/beagleboard-gsoc/711XmP7jFMc](https://groups.google.com/forum/#!topic/beagleboard-gsoc/711XmP7jFMc)
* IRC Nickname: pratimugale (#beagle-gsoc)