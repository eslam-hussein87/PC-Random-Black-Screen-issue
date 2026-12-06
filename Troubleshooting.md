# Troubleshooting History

This file records the troubleshooting steps in the order they were described. Exact dates are not included where they have not been confirmed.

## Initial configuration and symptoms

- The PC was using an ASUS Dual RTX 5060 8GB.
- The system initially worked normally for several days.
- The intermittent black-screen problem then began.
- During an incident, the display turns black while the fans continue spinning.
- Some incidents are followed by an automatic restart; in others, the PC remains powered on with no display recovery.
- The problem has occurred during gaming, browsing, light usage, and sometimes shortly after startup.
- No consistent relationship with temperature or system load has been identified.

## Graphics-card testing

1. **Original graphics card:** ASUS Dual RTX 5060 8GB. The issue began after several days of apparently normal operation.
2. **Alternative graphics card:** An NVIDIA GT 710 was installed for testing. The same issue occurred. The exact GT 710 board manufacturer/model has not been recorded.
3. **Warranty replacement:** The original RTX 5060 was replaced under warranty with another ASUS Dual RTX 5060 8GB. The problem continued with the replacement.

**Finding:** The symptom has occurred with three physical graphics cards: two ASUS Dual RTX 5060 8GB cards and one NVIDIA GT 710. This makes a fault unique to one individual GPU less likely, but does not identify the cause or rule out platform, power, compatibility, or software interactions.

## Driver and display testing

4. Clean NVIDIA driver installations were performed.
5. Different NVIDIA driver versions were tested.
6. The monitor refresh rate was changed from 70Hz to 60Hz. The problem continued.
7. The PC experienced another restart after the refresh rate had been changed to 60Hz.

**Finding:** These steps did not resolve the issue.

## SSD and Windows change

8. After the issue continued with the replacement RTX 5060, changing the SSD was suggested.
9. The previous Samsung EVO 500GB SSD was replaced with a Kingston 256GB SSD.
10. Windows was also changed/reinstalled as part of this SSD change.
11. The problem continued afterward.

**Important limitation:** Because the SSD and Windows installation were changed together, this was not an isolated SSD-only test and cannot independently rule out Windows/software factors.

## BIOS observation

12. A black-screen event was observed **once** while the user was inside the BIOS.
13. During that described BIOS incident, the fans continued running, the display did not return, and the PC did not automatically restart.

**Finding:** This single observation shows that the symptom has occurred outside normal Windows desktop use. It does not, by itself, identify a specific hardware component or conclusively rule out all software/firmware causes.

## Windows diagnostic records mentioned

The following were reported during earlier troubleshooting. Original screenshots, exported event details, or dump analysis should be added to `Evidence/` if available and reviewed before public sharing:

- `VIDEO_TDR_FAILURE` — BugCheck `0x00000116`
- `Kernel-Power` — Event ID `41`
- `BugCheck` — Event ID `1001`
- `LiveKernelEvent` — Code `193`
- Names mentioned in connection with the reports: `nvlddmkm.sys`, `dxgkrnl.sys`, `watchdog.sys`

Do not interpret Event ID 41 as proof of a faulty PSU. It indicates that Windows detected an unexpected shutdown/restart. Likewise, `0x00000116` indicates a video TDR failure, but does not by itself prove that the physical GPU is defective.

## Tests not yet confirmed as completed

- [ ] Test with a known-good, compatible PSU.
- [ ] Test RAM modules individually.
- [ ] Run a suitable memory diagnostic and record the result.
- [ ] Check motherboard/PCIe slot behavior with known-good components, where practical.
- [ ] Verify all motherboard and GPU power connectors are fully seated.
- [ ] Export full Event Viewer details for relevant events.
- [ ] Review relevant dump files with a debugger and preserve the analysis output.

## Diagnostic discipline

For each new test, record:

- Date and time.
- The single change made.
- Hardware/software configuration before and after the change.
- Whether the issue occurred.
- Whether the fans continued running.
- Whether the PC restarted automatically or required a manual restart.
- Any exact error code and a screenshot/export of the evidence.

Avoid changing several components or settings at once; doing so makes the result harder to interpret.
