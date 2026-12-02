# Windows 11 DISA STIG Hardening Lab

Hands-on lab taking a Windows 11 system through the DoD hardening and compliance cycle: **baseline scan → apply DISA STIG GPOs → rescan → manual STIG checks → document open findings (POA&M)**.

**Result:** Windows 11 STIG V2R11 compliance raised from **35.41% → 97.61%** (SCAP Compliance Checker), with remaining findings documented and manually reviewed in STIG Viewer.

> Status: ✅ Lab 1 complete (12/01/2026). 10 manual checks performed, open findings documented for POA&M. Remaining Not Reviewed rules and certificate remediation are listed under Next steps.

---

## Environment

| Component | Version / Detail |
|---|---|
| Host | MacBook Air (Apple M2, 8 GB RAM) |
| Hypervisor | UTM (QEMU, ARM64 virtualization) |
| Guest OS | Windows 11 Pro ARM64 (standalone, not domain-joined) |
| STIG | Microsoft Windows 11 STIG V2R11 (Benchmark date 30 Sep 2026) |
| SCAP content | Windows 11 STIG SCAP 1.3 Benchmark V2R11 |
| Scanner | DISA SCAP Compliance Checker (SCC) 5.15 |
| Checklist tool | DISA STIG Viewer 3.8.1 |
| Hardening | DISA STIG GPO Package (October 2026) applied with Microsoft LGPO 3.0 |

All DISA tools and content were downloaded from the DoD Cyber Exchange (public.cyber.mil) and are not redistributed in this repo.

---

## Process

1. **Build the VM.** Installed Windows 11 ARM64 in UTM and took a snapshot (`Baseline – unhardened`) before any changes.
2. **Stage the tools.** Copied the DISA content into the VM and extracted it with PowerShell (`Copy-Item`, `Unblock-File`, `Expand-Archive`).
3. **Baseline scan.** Imported the V2R11 SCAP benchmark into SCC 5.15 and ran a local scan.
4. **Harden.** Applied the DISA Windows 11 Computer and User GPOs using LGPO, following DISA's `Sample_LGPO.bat` method:
   ```powershell
   LGPO.exe /g "C:\STIG-Lab\GPO-Package\DoD Windows 11 v2r11\GPOs"
   gpupdate /force
   ```
   The DoD Notice and Consent Banner (NIST 800-53 AC-8) appeared at the next logon, confirming the policy applied.
5. **Rescan** with SCC and compared the results.
6. **Build the checklist.** Created a STIG Viewer checklist from the full manual STIG (257 rules) and imported SCC's XCCDF results to pre-fill the automated checks.
7. **Manual review.** Verified Not Reviewed rules by hand (PowerShell, registry, Settings), set status, and recorded evidence in Finding Details.
8. **Document open findings** with justification and mitigation (POA&M input).

---

## Results

### SCC scores (before → after)

| Benchmark | Baseline | After Win11 GPO |
|---|---|---|
| **Microsoft Windows 11 STIG V2R11** | **35.41%** | **97.61%** |
| Windows Defender Firewall | 25% | 25% *(GPO not yet applied)* |
| Microsoft Defender Antivirus | 26.87% | 26.87% *(GPO not yet applied)* |
| Microsoft Edge | 0% | 0% *(GPO not yet applied)* |

### STIG Viewer checklist (257 rules)

| Status | After SCC import | Current |
|---|---|---|
| Not a Finding | 204 | 210 |
| Not Reviewed | 38 | 28 |
| Not Applicable | 10 | 11 |
| Open | 5 | 8 |
| **STIG Viewer score** | 97% | **96%** |

The score dipped slightly after the manual review because hands-on checks uncovered three findings the scanner can't detect (V-268318, V-253476, V-253415).

### Screenshots

| Before (35.41%) | After (97.61%) |
|---|---|
| ![SCC baseline](screenshots/01_scc_baseline_35pct.png) | ![SCC after hardening](screenshots/05_scc_after_97pct.png) |

![DoD Notice and Consent Banner after GPO apply](screenshots/04_dod_logon_banner.png)

![STIG Viewer checklist status counts](screenshots/06_stigviewer_checklist_counts.png)

More: [LGPO apply output](screenshots/02_lgpo_apply_output.png) · [gpupdate warnings](screenshots/03_gpupdate_warnings.png) · [Manual check V-289260](screenshots/07_manual_check_V-289260.png)

---

## Manual checks performed

| Vuln ID | Requirement | How verified | Result |
|---|---|---|---|
| V-289260 | Prevent Windows apps from being activated by voice | `Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy` → `LetAppsActivateWithVoice = 2` | Not a Finding |
| V-257592 | Portproxy must not be enabled | `netsh interface portproxy show all` and registry check of `HKLM\SYSTEM\CurrentControlSet\Services\PortProxy` → none configured | Not a Finding |
| V-268317 | Copilot must be disabled | Found Copilot package present; removed with `Remove-AppxPackage -AllUsers` and `Remove-AppxProvisionedPackage -Online`; re-verified | Remediated → Not a Finding |
| V-288812 | Unused accounts disabled or removed | ADSI query from check text: only enabled account (labadmin) used today; built-in accounts disabled and renamed by GPO (Administrator → X_Admin, Guest → Visitor) | Not a Finding |
| V-288475 | Wi-Fi Direct adapters disabled | `Get-NetAdapter -InterfaceDescription "Microsoft Wi-Fi Direct*" -IncludeHidden` → no adapters | Not a Finding |
| V-268318 | Managed by Group Policy or MDM | `gpresult /R` → Standalone Workstation; `Get-Service IntuneManagementExtension` → not found | **Open** |
| V-253476 | Local admin password age + LAPS operational | Password set 11/28/2026 (pass); Event Viewer LAPS/Operational log → 0 events, LAPS not operational | **Open** |
| V-253445 | Legal notice (DoD banner) configured | `LegalNoticeText` registry value contains DoD banner; banner displayed at logon | Not a Finding |
| V-253415 | PowerShell transcription enabled | `EnableTranscripting = 1`, but `icacls C:\ProgramData\PS_Transcript` showed Users (RX) and CREATOR OWNER (F); directory not write-only | **Open** |
| V-253392 | Enhanced diagnostic data limited | `AllowTelemetry = 1` (Required/Basic); Enhanced not configured | Not Applicable |

Each STIG rule maps to a CCI, which maps to a NIST SP 800-53 control. Example: V-289260 → CCI-000381 → **CM-7 (Least Functionality)**. That's how STIG results become evidence for control implementation in the SSP.

---

## Open findings / POA&M

| Vuln ID | Finding | Reason open | Mitigation | Planned resolution |
|---|---|---|---|---|
| V-268318 | Not managed by GPO or MDM | Standalone VM; STIG GPOs applied locally with LGPO | Settings verified by SCC rescan; isolated lab | Join AD (domain GPO) or enroll in Intune |
| V-253476 | LAPS not operational | No AD/Entra ID backup directory; 0 LAPS events | Built-in admin disabled; only admin account uses 14+ char complex password | Join AD/Entra ID, configure Windows LAPS; AO approval for limitations |
| V-253415 | Transcript directory not restricted | Default GPO folder grants Users read and CREATOR OWNER full control | Single-user isolated lab; transcription enabled | Restrict ACL to write-only for Users or redirect to restricted share |
| V-253427 / V-253428 | DoD and External Root CA certs not installed | DISA InstallRoot not yet run; lab not on DoD networks | No DoD PKI resources accessed | Run DISA InstallRoot |
| V-253429 / V-253430 | DoD Interoperability / CCEB cross-certs not in Untrusted store | Same as above | Same as above | Run DISA InstallRoot / cross-certificate tooling |
| V-253259 | BitLocker not enabled | No virtual TPM on the VM | Isolated lab VM, no sensitive data at rest | Add virtual TPM or deploy on TPM 2.0 hardware, enable BitLocker |

---

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| Copy from the shared drive failed: `0x800700DF` (file size exceeds limit) | Windows WebClient (WebDAV) caps file size at ~50 MB by default | Raised `HKLM\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\FileSizeLimitInBytes` to 4294967295 with `reg add`, then restarted the WebClient service |
| Admin PowerShell couldn't see mapped drive `Z:` | Drives mapped in a standard user session aren't visible to the elevated (admin) session under UAC | Remapped the drive / used a non-elevated session for file copies |
| Extract wizard failed on the network share | Windows won't extract archives directly from the WebDAV share | Copied to local disk first, then extracted |
| LGPO.exe not in the DISA GPO package | DISA expects Microsoft's tool to be supplied separately | Downloaded LGPO from the Microsoft Security Compliance Toolkit |
| `SECEDIT` exit code 1: "No mapping between account names and security IDs" | DISA user-rights settings reference domain groups (Domain Admins, Enterprise Admins) that don't exist on a standalone host | Expected on a standalone system; all other security template settings applied (63/63) |
| Device Guard settings failed to apply | VBS requires hardware virtualization support not exposed to the ARM guest | Documented as an open finding (platform limitation) |
| SCC produced no checklist for Windows 11 | SCC only auto-generates checklists for its bundled content; V2R11 was imported manually | Built the checklist in STIG Viewer and imported SCC's XCCDF results |
| First checklist showed 219 rules instead of 257 | It was built from the SCAP benchmark (automated rules only) instead of the manual STIG | Rebuilt the checklist from the `Manual-xccdf.xml` STIG file |

---

## Lessons learned

- Take a snapshot before every major change. It's the lab version of a rollback plan.
- Follow the vendor's documented method (DISA ReadMe, `Sample_LGPO.bat`) before improvising.
- Verify each manual check exactly as the check text describes, and record the command and result as evidence.
- Not every finding can be fixed. Some need documented justification and mitigation instead.
- In production, configuration changes go through change control and a security impact analysis first.

## Next steps

- [x] Baseline scan, GPO hardening, rescan (35.41% → 97.61%)
- [x] 10 manual checks with recorded evidence
- [x] Open findings documented with mitigation and planned resolution
- [ ] Run DISA InstallRoot to close the four certificate findings
- [ ] Fix V-253415 transcript directory permissions and re-verify
- [ ] Review remaining 28 Not Reviewed rules (including VBS/Credential Guard, expected Open on ARM)
- [ ] Apply Defender AV, Defender Firewall, and Edge GPOs and rescan
- [ ] Write a mini-SSP and POA&M for this system (Lab 3)

## Files

- `Win11-STIG-Lab_V2R11_report.html`: full STIG Viewer checklist export with status and evidence for all 257 rules. GitHub shows HTML as source, so download it and open it in a browser to read it.

## Skills demonstrated

DISA STIG implementation and validation · SCAP Compliance Checker · STIG Viewer checklists · Group Policy / LGPO · PowerShell · Windows registry and policy verification · RMF documentation (CCI → NIST 800-53 mapping, POA&M) · Troubleshooting
