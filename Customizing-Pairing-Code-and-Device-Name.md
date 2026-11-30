# Customizing the Pairing Code and Device Name in KeyCmd

This guide shows how to change your KVM's **Bluetooth pairing code** and
**Bluetooth device name** from the KeyCmd app. Both settings are saved on the
device itself, so they persist after powering off and remain in effect no matter
which phone connects.

**You need:** a KeyCmd version with these features and firmware that supports
them (current KeyMod and KVM-GO firmware do). If an option is missing or the
device does not respond, update the firmware.

## Where to find the controls

| What you want | Where to go |
| --- | --- |
| Change or read the pairing code | Connect to the KVM, open **Pairing & Security** |
| Rename the device or restore its factory name | Connect to the KVM, open the connection dialog, choose **Rename Device** |

Both screens require an active, paired connection. The app sends the commands
over the encrypted Bluetooth link; an unpaired phone cannot change either
setting.

## Part 1: Pairing code

### Reading the current code

Open **Pairing & Security**. On supported firmware the app reads the code from
the KVM and displays the six digits. If the section is empty, your firmware is
older and does not support code read-back — updating the firmware is the only
way to see the code in the app.

### Changing the code

1. In **Pairing & Security**, enter a new six-digit code and save.
2. The app writes it to the KVM and reads it back to confirm.
3. The new code applies **the next time a phone pairs**. Phones already paired,
   including the one you are using, keep working without re-entering anything.

Rules:

- Exactly six digits, `000000` to `999999`.
- You do not need the old code. Anyone who can use the paired phone can change
  it — so keep that phone locked.
- If the app reports an error or no code is shown, the firmware may be too old.
  Firmware update or USB is the fallback (see the
  [firmware wiki guide](https://github.com/TechxArtisanStudio/Openterface_KM/wiki/Customizing-Pairing-Code-and-Device-Name)).

**Why change it?** Every unit ships with the public code `666666`. Changing it
prevents a stranger nearby from pairing before you do on a fresh device.

## Part 2: Device name

### Changing the name

1. Open the connection dialog for the KVM and choose **Rename Device**.
2. The current name is pre-filled; edit it in the **New name** field.
3. Tap **Save**. The button is enabled only when the name is valid.
4. The KVM restarts about half a second after confirming. KeyCmd shows
   **Waiting for device to restart...** and reconnects automatically.

Name rules (checked by the app before sending):

- **1–20 UTF-8 bytes**, after trimming leading and trailing whitespace.
- No control characters; printable characters only.
- The counter next to the field shows `bytes/20`. Note this counts **bytes**,
  not characters: non-ASCII characters such as accented letters or Chinese use
  more than one byte each.

The name is stored on the KVM, so it survives power-off and appears correctly
in other phones' Bluetooth lists.

### Restoring the factory name

In the same **Rename Device** screen, tap **Reset to Factory Name**. The device
restarts as with a normal rename. Factory names are `KeyMod` for KeyMod models
and `KVM-GO` for KVM-GO.

A full factory reset (Reset Pairing in the app, or holding the KVM's BOOT button
about five seconds) also restores the factory name.

## Part 3: What to expect

| Question | Answer |
| --- | --- |
| Does changing the code disconnect my phone? | No. It only affects the next phone that pairs. |
| Does renaming disconnect me? | Briefly — the KVM restarts, and KeyCmd reconnects on its own. |
| Are the settings kept after power-off? | Yes, both are stored in the device's Flash memory. |
| Is the name a password? | No. It is a public label; keep the pairing code private instead. |
| Does renaming change the Bluetooth address? | No, only the displayed name. |
| Can I rename from an unpaired phone? | No. You must be paired and connected first. |

## Part 4: Troubleshooting

**"No response from the device" when renaming.**
The firmware may not support renaming, or the link dropped before it replied.
Update the firmware and retry while connected.

**"The device rejected the new name" (with a code such as 0x..).**
The name was empty, too long, or contained disallowed characters. Keep it
within 20 UTF-8 bytes and printable.

**Stuck at "Waiting for device to restart...".**
The KVM restarted but was not found within 20 seconds. Use the app's scan
button to find it manually. The new name is already saved.

**The new name does not appear in Bluetooth settings.**
iOS caches names. Forget the KVM in iOS Bluetooth settings and scan again;
KeyCmd itself shows the updated name after reconnecting.

**The app shows no current pairing code.**
Your firmware predates the read-back command. Update the firmware; changing the
code may still work without read-back, but you cannot verify it in the app.

**I changed the code and now a new phone cannot pair.**
Make sure the new phone enters the **new** six digits. If the KVM's single
pairing slot is still occupied, remove the old pairing first — see the
[One-Time Invite Code guide](One-Time-Invite-Code) for a way to hand over
without revealing the code at all.

## Related guides

- [One-Time Invite Code](One-Time-Invite-Code) — let another phone take over
  without revealing the permanent pairing code.
- [Firmware guide: Customizing the Pairing Code and Device Name](https://github.com/TechxArtisanStudio/Openterface_KM/wiki/Customizing-Pairing-Code-and-Device-Name)
  — includes USB command frames for advanced users.
