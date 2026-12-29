---
title: "ReBIOS: Get legacy BIOS back on UEFI-only systems"
description: "Top Hacker News engineering discussion: ReBIOS: Get legacy BIOS back on UEFI-only systems."
slug: "rebios-get-legacy-bios-back-on-uefi-only-systems"
category: "system-design"
tags:
  - "hackernews"
  - "system-design"
difficulty: "Intermediate"
readingTime: "5 min read"
published: "2026-12-29"
updated: "2026-12-29"
source: "hackernews"
sourceUrl: "https://github.com/ReBIOS-Project/ReBIOS"
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-29T14:53:27Z"
version: "1.0"
---

## TL;DR

ReBIOS is a specialized shim layer that implements a Compatibility Support Module (CSM) for modern UEFI-only firmware environments, enabling the execution of legacy 16-bit BIOS-mode kernels and real-mode option ROMs. It functions by intercepting UEFI boot services and providing a virtualized interrupt vector table and BIOS data area, allowing legacy-dependent systems to run on contemporary bare-metal hardware that has deprecated traditional CSM.

## Problem

Modern hardware vendors (OEMs) have largely phased out native CSM support in UEFI firmware, effectively bricking legacy infrastructure that relies on 16-bit real-mode initialization. This creates critical bottlenecks in three specific engineering scenarios:

1.  **Legacy OS Preservation:** Industrial control systems, proprietary embedded diagnostic tools, and specific legacy Linux kernels (v2.6 or older) require an Interrupt Descriptor Table (IDT) mapped to real-mode memory addresses (0x0000-0x0400).
2.  **Hardware-Level Drivers:** Older expansion cards (NICs, HBAs) often rely on on-board BIOS option ROMs to execute during the POST phase. UEFI systems without a CSM block these ROMs from executing, rendering the peripheral invisible to the OS loader.
3.  **Bootloader Incompatibility:** Older chain-loading mechanisms (e.g., GRUB v1, LILO) expect a BIOS-based disk drive geometry (INT 13h) which is non-existent in native UEFI mode, leading to immediate boot failures after hardware refresh cycles.

## Core Concept

The core concept of ReBIOS is the **EFI-to-BIOS Translation Layer**. It acts as a hypervisor-lite that wraps the UEFI boot process and performs "thunking" between the UEFI environment and the legacy BIOS interrupt structure.

*   **Interrupt Shadowing:** ReBIOS hooks `EFI_BOOT_SERVICES` and constructs a fake BIOS Data Area (BDA) in low memory.
*   **Thunking Layer:** Translates UEFI service calls into legacy INT 10h (Video), INT 13h (Disk), and INT 16h (Keyboard) calls.
*   **Memory Map Invariants:** ReBIOS must guarantee the integrity of the EBDA (Extended BIOS Data Area) so that legacy software attempting to manipulate physical address 0x00000000 does not trigger a page fault in the protected UEFI environment.

## How It Works

1.  **Handover:** The UEFI firmware executes the ReBIOS binary as an EFI application (.efi).
2.  **Hooking:** ReBIOS allocates a reserved block of memory and patches the IVT (Interrupt Vector Table) entries to redirect BIOS requests to its internal shim functions.
3.  **Simulation:** When the legacy kernel or driver issues an `int 13h` call, the CPU generates an exception; ReBIOS catches this, maps the logical disk block to the UEFI `EFI_BLOCK_IO_PROTOCOL`, performs the I/O, and returns control via `IRET`.
4.  **Execution:** The legacy code executes in a simulated 16-bit environment while the underlying hardware remains under the control of the UEFI protocol stack.

```text
+-------------------------------------------------------+
|                 Legacy BIOS Kernel                    |
|       (Issues INT 13h / INT 10h interrupts)           |
+---------------------------|---------------------------+
                            |
+---------------------------v---------------------------+
|             ReBIOS Translation Layer (Shim)           |
| (Redirects INT calls to EFI_PROTOCOL services)        |
+---------------------------|---------------------------+
                            |
+---------------------------v---------------------------+
|              UEFI Boot Services/Runtime               |
|      (EFI_BLOCK_IO, EFI_GRAPHICS_OUTPUT, etc.)        |
+-------------------------------------------------------+
```

## Architecture

ReBIOS sits at the lowest level of the software stack, effectively replacing the standard bootloader:

*   **Upstream:** ReBIOS interfaces directly with the hardware abstraction layer (HAL) provided by the UEFI firmware via `EFI_SYSTEM_TABLE`.
*   **Downstream:** It exports an emulated legacy interface to the legacy OS kernel.
*   **Boundary Isolation:** By running within the UEFI shell/boot sequence, it is isolated from the main OS memory space once the legacy kernel has initialized its own driver stack.
*   **Scaling:** This is a single-node, hardware-bound solution. It does not scale across networks; it is strictly an infrastructure-level "bridge" for physical server life-cycle management.

## Example

The following implementation highlights the interface for intercepting disk access requests (INT 13h) and mapping them to UEFI Block I/O.

```c
#include <Uefi.h>
#include <Protocol/BlockIo.h>

// Simulated BIOS INT 13h structure
typedef struct {
    UINT16 AH; // Function code
    UINT16 DL; // Drive number
    // ... other registers
} Registers16;

EFI_STATUS HandleInt13(Registers16 *regs, EFI_BLOCK_IO_PROTOCOL *BlockIo) {
    if (regs->AH == 0x02) { // Read Sectors function
        EFI_LBA lba = /* Logic to extract from registers */;
        VOID *buffer = /* Legacy memory pointer */;
        
        // Translate BIOS call to UEFI Protocol
        EFI_STATUS status = BlockIo->ReadBlocks(BlockIo, BlockIo->Media->MediaId, 
                                                lba, 512, buffer);
        
        if (EFI_ERROR(status)) {
            // Signal CF (Carry Flag) error back to legacy kernel
            return status;
        }
    }
    return EFI_SUCCESS;
}

// Main ReBIOS entry point
EFI_STATUS EFIAPI UefiMain(EFI_HANDLE ImageHandle, EFI_SYSTEM_TABLE *SystemTable) {
    // 1. Locate Block IO Protocol
    // 2. Install Interrupt Hooks
    // 3. Jump to Legacy OS Entry Point (usually 0x7C00)
    return EFI_SUCCESS;
}
```

## Common Pitfalls

1.  **Memory Map Conflicts:** Legacy OSes often expect certain memory regions (like the 640k-1MB hole) to be writable. UEFI firmware may mark these as reserved/read-only, leading to immediate system hangs. **Mitigation:** Use `AllocatePool` with `EfiBootServicesData` and manually remap legacy regions during initialization.
2.  **ACPI Table Injection:** Legacy kernels often require specific ACPI tables (e.g., RSDP) to be in specific low-memory locations. UEFI doesn't guarantee this alignment. **Mitigation:** Copy/Create legacy-compliant ACPI tables at the standard BIOS offset (0x0E0000).
3.  **VGA/GOP Mismatch:** UEFI GOP (Graphics Output Protocol) is strictly linear. Legacy BIOS INT 10h mode switching is indexed. **Mitigation:** Implement a frame buffer translation buffer that converts VGA memory writes to GOP pixel writes.

## Interview Questions

1.  **Question:** Why can't we simply load a legacy kernel into RAM and jump to the entry point on a UEFI system without a translation layer?
    *   *Model Answer:* Because the hardware state is initialized in Protected/Long mode by UEFI. The CPU lacks the 16-bit Interrupt Descriptor Table (IDT) and the BIOS Data Area (BDA) which legacy kernels expect to exist at hardcoded physical memory addresses. Jumping directly results in a General Protection Fault.
2.  **Question:** In a high-availability environment, why is using ReBIOS generally considered a technical debt rather than a permanent architectural decision?
    *   *Model Answer:* ReBIOS relies on intercepting low-level interrupts, which introduces latency and non-deterministic behavior. It obscures the hardware's real capabilities and makes the system vulnerable to microcode updates or firmware changes that might break the thunking layer, making it an unsustainable "shim" compared to refactoring for native UEFI support.

## Further Reading

*   *UEFI Specification, v2.10*: Section 2.3 (Boot Service Protocols) and Section 12.1 (Compatibility Support Module).
*   *The Indispensable PC Hardware Book (Hans-Peter Messmer)*: Foundational understanding of the 16-bit Interrupt Vector Table.
*   *Tianocore/EDK2 Documentation*: The reference implementation for building UEFI applications and handling protocol hooks.
