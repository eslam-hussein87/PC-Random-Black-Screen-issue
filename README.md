# PC Random Black Screen Investigation

A technical case log documenting intermittent black-screen events and unexpected restarts on a Windows 10 desktop PC.

> **Status:** Unresolved. The root cause has not been confirmed.
>
> This repository records reported observations and troubleshooting steps. It does not establish that any particular component is defective.

## System specifications

| Component | Details |
|---|---|
| CPU | Intel Core i5-10400F |
| Motherboard | GIGABYTE B460M DS3H AC |
| BIOS | F8c |
| Original / replacement GPU | ASUS Dual RTX 5060 8GB (both cards) |
| Additional GPU tested | NVIDIA GT 710 (exact board manufacturer/model not recorded) |
| RAM | 16GB DDR4 (2 × 8GB) |
| PSU | T-Dagger 600W (exact model not recorded) |
| Previous SSD | Samsung EVO 500GB (exact model not recorded) |
| Current SSD | Kingston 256GB |
| Additional storage | 8TB HDD |
| Operating system | Windows 10 64-bit |
| Monitor | Samsung SyncMaster 2333SW Plus |

## Problem summary

The PC intermittently loses display output and shows a completely black screen.

Reported behavior:

- The display suddenly turns black.
- The fans continue spinning.
- In some incidents, the PC restarts automatically.
- In other incidents, the PC remains powered on but the display does not return.
- No "No Signal" message appears in the described incidents.
- The issue has occurred during gaming, browsing, light use, and sometimes shortly after startup.
- No consistent relationship with temperature or system load has been identified.

A black-screen event was observed **once** while the user was inside the BIOS. During that incident, the fans continued running, the display did not return, and the PC did not automatically restart.

## Key troubleshooting findings

- The issue occurred with the original ASUS Dual RTX 5060 8GB.
- The issue also occurred with an NVIDIA GT 710 installed for testing.
- The original RTX 5060 was replaced under warranty with another ASUS Dual RTX 5060 8GB. The issue continued with the replacement.
- Clean NVIDIA driver installations and testing different driver versions did not resolve the issue.
- Changing the monitor refresh rate from 70Hz to 60Hz did not resolve the issue.
- The Samsung EVO 500GB SSD was replaced with a Kingston 256GB SSD. Windows was also changed/reinstalled as part of this change. The issue continued afterward.

**Important interpretation:** Because the SSD and Windows installation were changed in the same troubleshooting step, this does not isolate the SSD as the cause or independently rule out Windows/software factors.

The issue has therefore been observed with three physical graphics cards, including two ASUS Dual RTX 5060 8GB cards. This makes a fault unique to one individual graphics card less likely, but does not identify the root cause or rule out power, motherboard, PCIe, compatibility, or software interactions.

## Windows diagnostic records previously reported

The following records were mentioned during earlier troubleshooting. Their exact details should be checked against the original Event Viewer / Reliability Monitor reports before publication:

- `VIDEO_TDR_FAILURE` — BugCheck `0x00000116`
- `Kernel-Power` — Event ID `41`
- `BugCheck` — Event ID `1001`
- `LiveKernelEvent` — Code `193`
- Mentioned module/component names: `nvlddmkm.sys`, `dxgkrnl.sys`, and `watchdog.sys`

These records have different meanings and do not, by themselves, prove that the graphics card is defective. For example, Kernel-Power Event ID 41 records an unexpected shutdown/restart; it does not identify the underlying cause.

## Tests not yet confirmed as completed

- Test with a known-good, compatible PSU.
- Test each RAM module individually and/or run a suitable memory test.
- Inspect/test the motherboard and PCIe slot, ideally with known-good components.
- Capture and analyze the relevant dump files and full event details.

Do not assume these components have been ruled out.

## Help requested

1. What is the safest and most informative next diagnostic test?
2. Could PSU instability or motherboard/PCIe power delivery cause these symptoms across multiple GPUs?
3. What evidence would distinguish a PSU, motherboard, RAM, CPU, firmware, or software-related problem?
4. How should the reported `0x00000116` and LiveKernelEvent 193 records be interpreted in this context?

Please suggest tests that isolate one component at a time. The goal is to identify the root cause rather than replace parts at random.

## Privacy note

Before adding evidence, remove or obscure personal information such as Windows usernames, email addresses, device serial numbers, product keys, Wi-Fi names, public IP addresses, and private file paths. Raw memory dumps may contain sensitive information; review them before sharing publicly.
