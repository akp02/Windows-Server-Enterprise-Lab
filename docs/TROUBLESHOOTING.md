# Troubleshooting cases and lessons

## Domain login difficulties

**Symptom:** User could not log in and repeated resets did not initially solve the problem.

**Investigation:** Checked user account state in Active Directory (`Enabled`, `LockedOut`, `PasswordExpired`), account logon name and legacy pre-Windows 2000 logon name. Inspected Security log Event ID **4625** (failed logon) on the workstation, along with account-credential validation events on the DC. Tested user logon after updating a password.

**Resolution observed:** A successful domain logon was eventually demonstrated with `whoami` returning `corp\mjohnson`. The accepted sign-in format was the correct domain account name; incorrectly specifying the identity caused confusion. **Caution:** `CORP\mjohnson` is a valid Windows down-level name syntax if entered correctly; the observed failure should not be generalized into a rule that a domain prefix is invalid. The domain also supports the UPN style `mjohnson@corp.example.test`.

**Takeaway:** Distinguish identity-format problems from account status and password issues. An account may be recognized while still requiring a password change. Use event evidence rather than reset credentials repeatedly.

## Windows client domain discovery

**Symptoms explored:** Domain join / rename confusion, DNS timeout / unknown DNS server label.

**Checks:** `ping 192.168.10.10` returned replies, `nslookup corp.example.test` resolved the domain to `192.168.10.10` despite a reverse-name timeout, and `nltest /dsgetdc:corp.example.test` successfully located `LAB-DC01`.

**Interpretation:** Failure to identify the *DNS server's own reverse lookup name* does not automatically mean forward domain DNS resolution has failed. Check both forward DNS and domain-controller discovery independently.

**Post-join rename:** An `Add-Computer` call reported successful domain join but a rename error. After reboot, checks confirmed domain membership, and the renamed hostname appeared in a subsequent verification. Do not assume an operation wholly failed when a multipart command reports a partial error; verify each result.

## Group Policy targeting

**Problem caught during build:** The workstation computer policy was initially linked to a user OU.

**Correction:** Created `Corp-Workstations`, placed `LAB-PC01` there and linked the computer-side GPO to it. `gpresult` subsequently listed the applied policy, the registry reported `600`, and an actual idle lock was observed.

**Takeaway:** Computer settings are applied based on the *computer object's* applicable GPO scope. Configuration screens alone do not prove policy processing or effective behavior.

## SMB and NTFS authorization

**Risk:** Inherited `CORP\Users` ACLs could expose data to unintended departments.

**Correction:** Disabled inheritance on each child department folder, converted ACEs to explicit entries, removed broad user entries, retained essential admin/SYSTEM access, added individual department group NTFS Modify and SMB Change rights.

**Evidence:** Group ACL listings plus allowed and denied tests from `LAB-PC01`. See [VALIDATION.md](VALIDATION.md).

## Domain controller recovery (offline database repair)

**Symptom:** I had forgotten the domain Administrator password and lost administrative access to the domain controller. A clone of the original VM was created to preserve it while troubleshooting, and the recovery clone required NTDS database repair — its offline Active Directory database could not be read or recovered cleanly.

**First approach (host-side, did not work):** From the Windows 11 host, mounted the server VM's disk and attempted to operate on the database files directly. This failed because the host's tools could not safely interpret Windows Server's on-disk database format — a host/guest Windows-version and database-compatibility limitation, not a configuration error.

**Working approach (native):** Booted the cloned domain controller into **Windows Recovery Environment (WinRE)**, used **DiskPart** to identify the correct Windows volume and recovery drive letters, then repaired and defragmented the offline Active Directory database using the built-in **ESENTUTL/ESE** tooling. Restored domain administrator access and corrected the protected Windows system utility and its original ownership and ACLs after the recovery procedure.

**Client recovery:** The Windows 11 client booted to a blank screen; switching its VirtualBox graphics controller to **VMSVGA** resolved the display. The client then authenticated through the recovered domain controller, confirming the identity chain worked end-to-end.

**Takeaway:** Repair an offline database in the operating system that owns it. Preserve the original VM as a rollback copy before changing anything, and create a working snapshot after validating the recovered state.

**Caution:** This was an isolated offline repair on a clone — separate from (and not a substitute for) the untested OVA import/restore process in [SECURITY.md](SECURITY.md).

## Next exercises (not represented as completed)

- Repeat verification after changes to group membership and sign-in token refresh.
- Introduce a deliberately broken permission in a **snapshot/copy**, troubleshoot with `Get-Acl`, then roll back.
- Validate OVA re-import/restore on a duplicate isolated VirtualBox network.
- Implement a dedicated file server and test recoverable backups.
