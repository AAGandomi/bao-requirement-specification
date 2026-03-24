# Modules Reference

These are all the modules of Bao Hypervisor.
The objects here reported shall be removed in future iterations.

A needs.json is expected to be produced from the Bao's architectural design
and the latest release to be fed in this repository's build process.

 
```{module-arch} core/cache
:id: SWM_CORE_CACHE
:impl: src/core/cache.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/config
:id: SWM_CORE_CONFIG
:impl: src/core/config.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/console
:id: SWM_CORE_CONSOLE
:impl: src/core/console.c
:statics: ND
:doxygen: ND
:status: Draft

This module implements the UART-based console of Bao, by
managing the configured UART resource and console buffer.

The following diagram has been produced for instructional purposes only and
does not necessarely include correct or complete information.

```{uml} core.console.static.puml


```



```{module-arch} core/cpu
:id: SWM_CORE_CPU
:impl: src/core/cpu.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/hypercall
:id: SWM_CORE_HYPERCALL
:impl: src/core/hypercall.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/init
:id: SWM_CORE_INIT
:impl: src/core/init.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/interrupts
:id: SWM_CORE_INTERRUPTS
:impl: src/core/interrupts.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/ipc
:id: SWM_CORE_IPC
:impl: src/core/ipc.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mem
:id: SWM_CORE_MEM
:impl: src/core/mem.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mmu/io
:id: SWM_CORE_MMU_IO
:impl: src/core/mmu/io.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mmu/mem
:id: SWM_CORE_MMU_MEM
:impl: src/core/mmu/mem.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mmu/vm
:id: SWM_CORE_MMU_VM
:impl: src/core/mmu/vm.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mmu/vmm
:id: SWM_CORE_MMU_VMM
:impl: src/core/mmu/vmm.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mpu/config
:id: SWM_CORE_MPU_CONFIG
:impl: src/core/mpu/config.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mpu/io
:id: SWM_CORE_MPU_IO
:impl: src/core/mpu/io.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mpu/mem
:id: SWM_CORE_MPU_MEM
:impl: src/core/mpu/mem.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mpu/vm
:id: SWM_CORE_MPU_VM
:impl: src/core/mpu/vm.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/mpu/vmm
:id: SWM_CORE_MPU_VMM
:impl: src/core/mpu/vmm.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/objpool
:id: SWM_CORE_OBJPOOL
:impl: src/core/objpool.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/platform
:id: SWM_CORE_PLATFORM
:impl: src/core/platform.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/remio
:id: SWM_CORE_REMIO
:impl: src/core/remio.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/shmem
:id: SWM_CORE_SHMEM
:impl: src/core/shmem.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/vm
:id: SWM_CORE_VM
:impl: src/core/vm.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} core/vmm
:id: SWM_CORE_VMM
:impl: src/core/vmm.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} lib/bitmap
:id: SWM_LIB_BITMAP
:impl: src/lib/bitmap.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} lib/printk
:id: SWM_CORE_LIB_PRINTK
:impl: src/lib/printk.c
:statics: ND
:doxygen: ND
:status: Draft

```
 
```{module-arch} lib/string
:id: SWM_LIB_STRING
:impl: src/lib/string.c
:statics: ND
:doxygen: ND
:status: Draft

```