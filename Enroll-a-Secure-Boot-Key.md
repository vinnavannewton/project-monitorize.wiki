# Enroll a Secure Boot Key

Project Moonbounce recommends disabling Secure Boot in your BIOS/UEFI settings to simplify VKMS setup. Disabling it removes Secure Boot protection.

If you prefer to keep Secure Boot enabled, follow this guide to enroll the signing certificate used by Monitorize VKMS.

If Secure Boot is already disabled, you can skip this guide.

## 1. Check Secure Boot

Open a terminal and run:

```bash
mokutil --sb-state
```

If it reports `SecureBoot enabled`, continue below.

## 2. Request key enrollment

These commands use DKMS’s default certificate location:

```bash
sudo mokutil --import /var/lib/dkms/mok.pub
```

When prompted:

1. Enter your administrator password for `sudo`.
2. Create a temporary enrollment password.
3. Enter the temporary password again to confirm it.

Remember this temporary password—you will enter it during the next boot. It does not need to be your Linux login password.

If the certificate file does not exist, use the certificate path shown in your VKMS installation log. Some systems use a different location. Do not generate or delete signing keys just to follow this guide.

If the command reports that the certificate is already enrolled, skip to verification.

## 3. Reboot and open MOK Manager

Save your work, then run:

```bash
sudo reboot
```

Watch the screen as the machine starts.

When the blue screen displays **“Press any key to perform MOK management”**, press a key immediately, before the countdown ends.

For a virtual machine, open its console in your VM manager before rebooting. This screen appears before Linux starts.

## 4. Enroll the key

Use the keyboard to select:

1. **Enroll MOK**
2. **Continue**
3. **Yes**

Enter the temporary enrollment password you created earlier, then select **Reboot**.

The screen may show no characters while you type the password. That is normal.

## 5. Verify enrollment

After Linux starts, run:

```bash
sudo mokutil --test-key /var/lib/dkms/mok.pub
```

It should report that the certificate is already enrolled. Use your actual certificate path if it differs.

Return to Monitorize and retry the VKMS installation or update if it previously failed. Follow any restart instruction, then verify:

```bash
monitorize-vkms verify
```

## Missed the blue screen?

Boot into Linux and run the enrollment command again:

```bash
sudo mokutil --import /var/lib/dkms/mok.pub
```

Follow the prompts, then reboot and watch for the countdown. If enrollment is already pending, reboot and try again.

If MOK Manager never appears, your system may not be booting through shim. These instructions require a shim/MOK setup; consult your distribution’s Secure Boot documentation.

## Will I need to repeat this?

Normally, enrollment is required only once for the same signing key. Routine VKMS and kernel updates should not require enrollment again while that key remains enrolled and is still used to sign the module.

A replacement signing key or cleared firmware enrollment may require repeating the process.

## References

- [DKMS Secure Boot documentation](https://github.com/dkms-project/dkms#secure-boot)
- [MOK enrollment screen instructions](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/gnome-software-integration.html#machine-owner-key-enrollment)