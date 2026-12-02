# Secure Boot

Omarchy offers opt-in UEFI Secure Boot on x86_64 with Omarchy-signed bootloaders and kernels. You do not generate, store, or rotate kernel signing keys on your machine. Omarchy signs `systemd-boot` and `linux-omarchy` centrally with a hardware-backed certificate authority, and `omarchy-boot-secure` enrolls Omarchy's public Root CA alongside Microsoft's keys.

This page covers how to enable and manage Secure Boot and how the trust chain, boot layout, and kernel hardening work. For the underlying `systemd-boot` store and snapshot pipeline, see [`docs/boot.md`](boot.md).

## For users

### Requirements and trade-offs

Before enabling Secure Boot, confirm your machine meets these requirements:

- **Architecture and firmware:** x86_64 with UEFI firmware. BIOS/legacy boot is not supported.
- **Bootloader:** `systemd-boot` in its active state. Check the active loader with `omarchy-boot-backend`. Any eligible UEFI Limine install (including new dual-boot or free-space installs) must switch first with _Update > Secure Bootloader_ (`omarchy-update-secure-bootloader`), which requires two successful boots to finish. Confirm `Switch: active` with `omarchy-boot-switch status` before continuing. Switching removes Limine snapshots and can drop other OS entries from the boot menu.
- **Package channel:** Your configured Omarchy channel must provide `omarchy-boot-secure`, `systemd-boot-omarchy-signed`, and a signed `linux-omarchy` kernel.
- **Hardware security features:** TPM 2.0 (`/dev/tpmrm0`) and hardware IOMMU (Intel VT-d or AMD-Vi) enabled in UEFI firmware.
- **No active DKMS modules:** Under `lockdown=integrity`, the kernel refuses unsigned modules built locally by DKMS. Preflight checks `dkms status`, `/var/lib/dkms`, and installed `*-dkms` packages. Remove any `*-dkms` packages and leftover module trees under `/var/lib/dkms`. Supported out-of-tree drivers ship as prebuilt, kernel-signed packages (`linux-omarchy-nvidia-open`, `linux-omarchy-nvidia-580xx`, `linux-omarchy-ipu7`, `linux-omarchy-v4l2loopback`, `linux-omarchy-openrazer`).
- **Firmware Setup Mode (or existing `sbctl` ownership keys):** Your UEFI firmware must let you clear Secure Boot keys into Setup Mode so `omarchy-boot-secure` can enroll Omarchy's Root CA. Machines that already manage keys with `sbctl` in User Mode can append Omarchy's Root CA to `db` without clearing `PK` or `KEK`.
- **Hibernation trade-off:** `lockdown=integrity` blocks resuming unverified hibernation images, so hibernation is unavailable while Secure Boot is enabled.

Hardware and firmware not supported for opt-in Secure Boot today:

- **Intel and T2 Macs (`linux-t2`), Steam Deck, HP ZBook Ultra G3a 16, and ARM (`aarch64`).** `omarchy-boot-secure --check` detects these and refuses before making any changes.
- **Laptops whose OEM firmware omits Secure Boot key management (such as many Razer Blade AMI Aptio builds).** Without Setup Mode, custom CAs cannot be enrolled. Those models require a Microsoft-signed shim (see [Roadmap: Microsoft-signed shim](#roadmap-microsoft-signed-shim)).

### Enabling Secure Boot

1. **Update Omarchy and confirm `systemd-boot` is active.** Run `omarchy update` and reboot if a new kernel was installed. If you migrated from Limine with `omarchy-update-secure-bootloader`, verify `omarchy-boot-switch status` reports `Switch: active`.

2. **Install `omarchy-boot-secure`.** This also pulls `systemd-boot-omarchy-signed`, `sbctl`, `sbsigntools`, and `efibootmgr`:

   ```bash
   omarchy-pkg-add omarchy-boot-secure
   ```

3. **Run the host preflight check.** Verify your hardware, kernel signature, signed bootloader, and DKMS state before touching UEFI settings:

   ```bash
   sudo omarchy-boot-secure --check
   ```

   `--check` validates host prerequisites. `enable` additionally runs `omarchy-boot-sync secure-check` to verify the boot store, ESP, and that no Omarchy UKI one-shot boot is armed.

4. **Enter UEFI Setup Mode (one-time BIOS step).** If you dual-boot Windows with BitLocker, suspend BitLocker **before** changing any Secure Boot keys or settings (see [Dual-booting Windows and BitLocker](#dual-booting-windows-and-bitlocker)) — this applies to both Setup Mode and User Mode `db` updates. Skip key clearing if you already have `sbctl` ownership keys in User Mode or if Omarchy's Root CA is already enrolled. If you hold custom Secure Boot keys you want to keep, back them up before clearing keys. Reboot into UEFI settings with `systemctl reboot --firmware-setup` (or use your machine's firmware hotkey at power-on) and clear **all** Secure Boot keys so the firmware enters Setup Mode. You do not need to copy any key files onto a USB drive because Omarchy's Root CA is already installed on disk. Do **not** choose "Restore Factory Keys", Dell's "Reset All Keys", or "Reset BIOS Defaults".

   | Firmware / Vendor | Where to enter Setup Mode |
   |---|---|
   | **Framework (InsydeH2O)** | _Security > Secure Boot > Erase all Secure Boot Settings_ (keep _Enforce Secure Boot_ enabled). |
   | **Dell** | _Boot Configuration > Secure Boot > Expert Key Management > Enable Custom Mode > Delete All Keys_. Leave _Custom Mode_ enabled (disabling it restores factory keys) and avoid _Reset All Keys_. On Dell XPS desktops with discrete GPUs (such as XPS 8950/8960), switch the monitor to the integrated display output if POST goes blank after deleting keys. |
   | **ThinkPad / Lenovo** | Use the model-specific option under _Security > Secure Boot_ that clears **all** Secure Boot keys. Options that clear only `PK` can leave `KEK` and `db` populated and immutable. |
   | **AMI Aptio (ASUS, MSI, Gigabyte, desktops)** | _Security_ or _Boot > Secure Boot > Secure Boot Mode: Custom > Key Management > Clear Secure Boot Keys_ (or _Delete all Secure Boot variables_). |

5. **Enroll Omarchy's CA and switch the ESP to Type 1 entries that reference signed kernels.** Boot back into Omarchy and run:

   ```bash
   sudo omarchy-boot-secure enable
   ```

   In Setup Mode, `enable` publishes the Omarchy-signed `systemd-boot` loader and Type 1 entries with the required kernel switches, backs up any remaining EFI Secure Boot variables, enrolls Omarchy's Root CA together with Microsoft's keys (and firmware built-in keys where supported), and guards `/etc/initcpio/post/sbctl`. Re-running `sudo omarchy-boot-secure enable` after enrollment is safe and idempotent: when Omarchy's Root CA is already in `db` and `SetupMode=0`, it skips firmware key enrollment while still refreshing backups, `sbctl` untracking, ESP entries, and the hook guard.

6. **Enable Secure Boot in UEFI and verify.** Reboot. Many boards enable Secure Boot automatically once keys are enrolled. If yours leaves Secure Boot off, open UEFI settings and set **Secure Boot** to **Enabled**. After booting back into Omarchy, verify all 14 checks pass:

   ```bash
   sudo omarchy-boot-secure status
   ```

After this one-time setup, you do not need to enter BIOS again. Future `linux-omarchy` and `systemd-boot-omarchy-signed` updates arrive already signed by Omarchy.

> [!IMPORTANT]
> Never run `sbctl sign` on Omarchy's kernel (`vmlinuz`) or `systemd-boot`. Both binaries arrive pre-signed by Omarchy, and `omarchy-boot-secure` verifies single-signature Authenticode images so a locally re-signed binary is rejected.

### Dual-booting Windows and BitLocker

In Setup Mode, `omarchy-boot-secure enable` enrolls Microsoft's UEFI certificates (`--microsoft`) alongside Omarchy's Root CA. It also passes `--firmware-builtin` when the firmware exposes `dbDefault` or `KEKDefault` and the board is not ASUS or Gigabyte. In User Mode append, `enable` updates only `db` (adding Omarchy's Root CA together with `sbctl`'s local and configured custom `db` certificates) and leaves existing `PK` and `KEK` intact.

Because option ROM and Windows signing trust depends on which certificates your firmware exposes and retains, boot Windows directly through your firmware boot menu after enrollment to confirm it starts cleanly.

If your Windows installation uses **BitLocker**, suspend protection before changing any Secure Boot keys or settings (including User Mode `db` updates) so Windows does not ask for your recovery key on the next boot:

1. In Windows, open an elevated PowerShell and suspend BitLocker across reboots. Keep your 48-digit BitLocker recovery key handy as a backup:

   ```powershell
   Suspend-BitLocker -MountPoint C: -RebootCount 0
   ```

2. Complete the Omarchy Secure Boot setup steps above and confirm `sudo omarchy-boot-secure status` passes.

3. Boot into Windows via its firmware boot entry, verify `Confirm-SecureBootUEFI` returns `True` in PowerShell, and resume BitLocker so it reseals its TPM protector (including PCR 7 when configured in your BitLocker profile) against the updated `db`:

   ```powershell
   Resume-BitLocker -MountPoint C:
   ```

### Disabling Secure Boot

To turn Omarchy Secure Boot off and return to standard UKI boot entries:

1. If you dual-boot Windows with BitLocker, suspend BitLocker first (see [Dual-booting Windows and BitLocker](#dual-booting-windows-and-bitlocker)) before turning Secure Boot off or restoring factory keys.

2. Reboot into UEFI firmware settings and set **Secure Boot** to **Disabled**.

3. Boot back into Omarchy and run:

   ```bash
   sudo omarchy-boot-secure disable
   ```

`omarchy-boot-secure disable` refuses while firmware still reports `SecureBoot=1` so you cannot accidentally leave your ESP unbootable on the next reboot. Disabling switches back to UKIs (unsigned unless `signing=required` is set in boot state) and removes the managed `/etc/initcpio/post/sbctl` guard, while leaving enrolled UEFI keys and the packaged signed loader in place. Once disabled, you may optionally restore factory keys in BIOS, and then boot Windows to resume BitLocker under your final firmware settings.

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Active DKMS modules (...) cannot load under lockdown=integrity` | Remove the listed `*-dkms` package and any leftover module tree under `/var/lib/dkms`, or switch to a prebuilt signed package such as `linux-omarchy-nvidia-open` or `linux-omarchy-nvidia-580xx`, then re-run `--check`. |
| `File is immutable: /sys/firmware/efi/efivars/KEK-...` or `db-...` | Only the Platform Key (`PK`) was cleared, leaving `KEK` and `db` populated. Use the firmware option that clears **all** Secure Boot keys (such as _Erase all Secure Boot Settings_, _Delete All Keys_, or _Clear Secure Boot Keys_), reboot, and retry `sudo omarchy-boot-secure enable`. |
| `Stored kernel image has an extra signature` or `Signed systemd-boot loader has an extra signature` | `sbctl` tracked and double-signed an Omarchy binary. Untrack the reported path with `sudo sbctl remove-file <path>`, reinstall `linux-omarchy` or `systemd-boot-omarchy-signed`, run `sudo omarchy-boot-rebuild`, and retry. |
| `No Setup Mode / Key Management option in BIOS` | Some OEM laptops hide Secure Boot key management in firmware. Those models cannot enroll custom CAs and must wait for the Microsoft-signed shim. |
| `Omarchy Secure Boot is enabled` during factory reset or old snapshot restore | Turn Secure Boot off in firmware and run `sudo omarchy-boot-secure disable` before running a factory reset or restoring a snapshot that lacks Secure Boot support. |

## How it works

### Trust chain and signing architecture

Omarchy uses a two-tier PKI owned by the Omacom Foundation:

- **Root CA:** `O=Omacom Foundation, CN=Omarchy Secure Boot CA` (valid 2026-11-24 through 2041-11-24). The public certificate is committed in this repository at `default/boot/omarchy-secure-boot-ca.der` and `default/boot/omarchy-secure-boot-ca.pem`, and installed under `/usr/share/omarchy/default/boot/`. Its DER SHA-256 fingerprint is `b9b3aef73dd1b80336f2ecd768a96d7697decbc1e22e23c6f9311c069c997307`.
- **Signing key:** `O=Omacom Foundation, CN=Omarchy Secure Boot Signing 1`, an RSA-4096 Authenticode signing certificate chained to the Root CA and backed by a hardware security module.

Package builds never hold Secure Boot private keys:

1. `systemd-boot-omarchy-signed` builds a reproducible x86_64 `systemd-boot` EFI binary embedding Omarchy's `.sbat` metadata (`systemd-boot.omarchy,1,Omarchy,systemd-boot-omarchy-signed,...`). `linux-omarchy` builds the kernel PE image (`vmlinuz`).
2. Detached DER PKCS#7 Authenticode signatures, keyed by the raw PE binary's SHA-256 digest, are committed in `omarchy-pkgs` under `release/efi-signatures/<sha256>.sig`.
3. At publish time, `bin/efi-sign-pkg` attaches the matching detached signature to the built PE binary inside the package archive and verifies the single-signature image against the Root CA with `sbverify`. If a signature is missing, malformed, or fails verification, publishing stops and no package channel is updated.

On the user's machine, `omarchy-boot-secure` verifies the on-disk Root CA against the compiled-in SHA-256 digest before enrolling it. In Setup Mode, UEFI permits unauthenticated writes to `PK`, `KEK`, and `db`. `omarchy-boot-secure` invokes `sbctl create-keys` (which creates local `PK`, `KEK`, and `db` keys for UEFI ownership) if none exist, enrolls Omarchy's Root CA via `--custom` alongside `--microsoft` (and `--firmware-builtin` where supported), and installs a managed `/etc/initcpio/post/sbctl` guard so `sbctl` never signs Omarchy's kernels during initramfs generation. In User Mode with existing `sbctl` keys, `omarchy-boot-secure` appends Omarchy's Root CA to `db` without replacing `PK` or `KEK`, or skips enrollment if the CA is already present in `db`.

### Boot chain and ESP layout

When Secure Boot is off, `omarchy-boot-sync` builds local Unified Kernel Images (UKIs) in `$ESP/EFI/Linux/`, where `$ESP` is the mounted EFI System Partition (`/efi` or `/boot`) and `<ns>` is the first eight characters of `/etc/machine-id`. Because a UKI bundles a machine-specific initramfs and kernel command line, a central signing authority cannot sign it in advance.

When `secure_boot=enabled` is set in `/var/lib/omarchy/boot/state`, `omarchy-boot-sync` switches from UKIs to **Boot Loader Specification Type 1** entries:

| ESP path | Contents | Verification |
|---|---|---|
| `$ESP/EFI/systemd/systemd-bootx64.efi` | Signed `systemd-boot` from `/usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed` | Single-signature `sbverify` against Omarchy Root CA |
| `$ESP/EFI/BOOT/BOOTX64.EFI` | Signed `systemd-boot` fallback copy, written when absent or when the existing file is `systemd-boot` or Limine (third-party fallbacks are preserved) | Single-signature `sbverify` against Omarchy Root CA |
| `$ESP/omarchy-<ns>/<image>/vmlinuz` | Unmodified signed kernel from the boot store | Single-signature `sbverify` against Omarchy Root CA |
| `$ESP/omarchy-<ns>/<image>/initramfs.img` | Machine-specific initramfs from the boot store | Non-empty regular file inside the machine namespace |
| `$ESP/loader/entries/omarchy-<ns>-<image>.conf` | Live Type 1 entry pointing at `vmlinuz` and `initramfs.img` | Generated by `omarchy-boot-sync` |
| `$ESP/loader/entries/omarchy-<ns>-<image>-previous.conf` | Previous verified signed image (`Omarchy (previous)`) when a distinct retained image exists | Preserved across kernel updates for rollback |
| `$ESP/loader/entries/omarchy-<ns>-<image>-snapshot-N.conf` | Read-only snapshot entries (`noresume` appended) | Generated from pinned signed images |

Every Type 1 entry generated under `secure_boot=enabled` carries these kernel command-line switches automatically (defined as `SECURE_BOOT_SWITCHES` in `bin/omarchy-boot-sync`):

- `lockdown=integrity` — enforces Linux kernel integrity lockdown.
- `iommu.passthrough=0` — selects translated DMA as the default IOMMU domain mode instead of passthrough.
- `intel_iommu=on` — enables Intel VT-d DMA remapping on Intel platforms (ignored harmlessly on AMD, where AMD-Vi is enabled by default).
- `sysctl.kernel.kexec_load_disabled=1` — disables `kexec` from boot so the running kernel cannot be replaced without going through UEFI Secure Boot again.

State transitions run through `omarchy-boot-sync` under its boot store lock. `secure-check` validates prerequisites without mutating the ESP. `secure-enable` syncs the verified signed loader and writes Type 1 entries before setting `secure_boot=enabled` and retiring unsigned UKIs. `secure-disable` returns to UKIs and sets `secure_boot=off`. During `omarchy-boot-secure enable` in Setup Mode, the signed loader and Type 1 entries are published **before** `PK` enrollment so a power loss mid-enrollment never leaves an unsigned default boot entry behind.

### Kernel hardening and module signing

`linux-omarchy` ships with Secure Boot hardening built into the standard kernel so you do not switch to a separate kernel flavor:

- **`CONFIG_LOCK_DOWN_IN_EFI_SECURE_BOOT=y` with `CONFIG_LOCK_DOWN_KERNEL_FORCE_NONE=y`:** Firmware Secure Boot automatically activates kernel integrity lockdown at boot. Machines with Secure Boot disabled stay unlocked unless `lockdown=` is passed on the kernel command line.
- **`CONFIG_MODULE_SIG=y`, `CONFIG_MODULE_SIG_ALL=y`, `CONFIG_MODULE_SIG_KEY_TYPE_ECDSA=y`, `CONFIG_MODULE_SIG_SHA512=y`:** Every in-tree module is signed with an ephemeral ECDSA/SHA-512 key generated during the kernel build and discarded when the build ends.
- **Prebuilt out-of-tree modules:** Split packages built alongside the kernel (`nvidia-open`, `nvidia-580xx`, `ipu7`, `v4l2loopback`, `openrazer`) are signed with that same ephemeral build key in lockstep with `linux-omarchy`. They load cleanly under `lockdown=integrity` without DKMS or MOK keys.
- **`# CONFIG_INTEGRITY_MACHINE_KEYRING is not set` and `CONFIG_SECONDARY_TRUSTED_KEYRING_SIGNED_BY_BUILTIN=y`:** Restricts which keys can authenticate signed kernel modules under lockdown, preventing third-party Machine Owner Keys from authorizing custom modules.
- **`CONFIG_BPF_LSM=y`, `CONFIG_DEBUG_INFO_BTF=y`, `CONFIG_IOMMU_DEFAULT_DMA_LAZY=y`:** Provides BPF LSM, BTF type metadata, and active IOMMU DMA translation expected by modern kernel security checks and anti-cheat attestation.

Under `lockdown=integrity`, the kernel blocks unsigned modules, direct kernel memory modification (`/dev/mem`, `/dev/kmem`, unprivileged PCI BAR writes), and unverified hibernation images. `sysctl.kernel.kexec_load_disabled=1` blocks runtime kernel replacement.

### Snapshots, restore, and factory reset

- **Kernel rollback:** `omarchy-boot-sync` records `last_signed_<pkgbase>` in `/var/lib/omarchy/boot/state` as the last published signed image for the preferred kernel. When a distinct retained image still verifies, it publishes `Omarchy (previous)` on the ESP so you can boot the previous kernel, initramfs, and command line against the live root if a kernel update fails (it does not roll back installed packages). Committing a snapshot restore clears `last_signed_*` history.
- **Snapshot restore:** Snapshot eligibility depends on the pinned image and the target root's tools, not simply on when Secure Boot was enabled. When `secure_boot=enabled`, `omarchy-boot-sync restore-stage` checks five invariants before arming a one-shot maintenance entry: the target snapshot's `omarchy-boot-sync` supports Secure Boot, the snapshot contains `sbverify`, the snapshot's `systemd-bootx64.efi.signed` verifies against the Omarchy Root CA, and both the snapshot's and the live image's `vmlinuz` verify against the Omarchy Root CA. Snapshots failing any check are refused until Secure Boot is disabled.
- **Factory reset:** `omarchy-system-factory-reset` refuses while `secure_boot=enabled` in boot state. It instructs you to turn Secure Boot off in firmware and run `omarchy-boot-secure disable` first.

### Posture verification (`omarchy-boot-secure status`)

`sudo omarchy-boot-secure status` runs 14 local checks from UEFI NVRAM through the running kernel and ESP files, exiting non-zero if any check fails. `omarchy-boot-sync verify` additionally enforces byte-for-byte initramfs equality and all four `SECURE_BOOT_SWITCHES` (including `intel_iommu=on`) when invoked (such as during `omarchy-boot-secure enable` and `omarchy-update-boot`).

| # | Check | What it verifies |
|---|---|---|
| 1 | `omarchy config` | `secure_boot=enabled` in `/var/lib/omarchy/boot/state` |
| 2 | `firmware secure boot` | UEFI `SecureBoot=1` and `SetupMode=0` |
| 3 | `omarchy CA in db` | Omarchy Root CA certificate (matching compiled SHA-256) is present in UEFI `db` |
| 4 | `TPM 2.0` | `/dev/tpmrm0` exists and `/sys/class/tpm/tpm0/tpm_version_major` equals `2` |
| 5 | `IOMMU` | At least one `/sys/kernel/iommu_groups/*` directory exists and every group's `type` starts with `DMA` |
| 6 | `lockdown` | `/sys/kernel/security/lockdown` is `[integrity]` or `[confidentiality]` and matches `/proc/cmdline` |
| 7 | `kexec disabled` | `/proc/sys/kernel/kexec_load_disabled` equals `1` |
| 8 | `BPF LSM + BTF` | `bpf` is active in `/sys/kernel/security/lsm` and `/sys/kernel/btf/vmlinux` is non-empty |
| 9 | `running kernel` | `/usr/lib/modules/$(uname -r)/vmlinuz` has a single valid signature from the Omarchy Root CA |
| 10 | `unsigned modules` | `/proc/sys/kernel/tainted` does not have bit 13 (`8192`, `TAINT_UNSIGNED_MODULE`) set |
| 11 | `ESP loader` | `$ESP/EFI/systemd/systemd-bootx64.efi` matches the packaged signed loader and passes single-signature `sbverify` |
| 12 | `ESP kernel` | Live Type 1 entry references a non-empty `initramfs.img`, carries `lockdown=integrity` or `lockdown=confidentiality`, `iommu.passthrough=0`, and `sysctl.kernel.kexec_load_disabled=1`, and its `vmlinuz` matches the stored image and passes single-signature `sbverify` |
| 13 | `sbctl tracking` | None of Omarchy's Secure Boot binaries are tracked in `sbctl`'s file database |
| 14 | `mkinitcpio sbctl hook` | When `sbctl`'s packaged post hook exists, `/etc/initcpio/post/sbctl` is an executable regular file carrying the managed Omarchy guard marker |

### Roadmap: Microsoft-signed shim

Opt-in Root CA enrollment establishes the signing, Type 1 boot, and kernel-lockdown stack today without changing how updates or runtime verification work. Adding a Microsoft-signed Omarchy `shim` on top of this stack removes the one-time BIOS Setup Mode step on firmware whose trust policy allows the Microsoft UEFI CA. Those machines — including laptops whose firmware hides Secure Boot key management — will boot directly with factory Secure Boot enabled, chaining from `shim` into the same Omarchy-signed `systemd-boot` and `linux-omarchy` binaries.
