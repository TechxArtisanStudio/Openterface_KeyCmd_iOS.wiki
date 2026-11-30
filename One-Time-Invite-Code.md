# One-Time Invite Code in KeyCmd

This guide shows how to use **One-time invite code** in the KeyCmd app to let
another phone take over your Openterface KVM, without telling anyone your
permanent pairing code.

**You need:** KeyCmd with this feature, and KeyMod firmware that supports
invite codes. If the option is missing or shows an update message, update the
firmware first — see [Troubleshooting](#troubleshooting).

## The short version

1. Connect your phone to the KVM in KeyCmd.
2. Open **Pairing & Security → One-time invite code** and tap **Issue invite code**.
3. Send the six-digit code to the other person (Share, AirDrop, a message —
   anything works).
4. They pair with the KVM in iOS Bluetooth settings and enter that code when
   asked for a PIN.
5. Their phone takes over. Your phone is disconnected. The code cannot be used
   again.

## About the code

| Item | Value |
| --- | --- |
| Format | Six digits |
| Valid for | 5 minutes by default, then it disappears |
| Uses | One successful pairing |
| Where it is stored | Only in the KVM's memory for that short time; not in the app, not in iCloud |

The code is a **temporary stand-in for your permanent PIN**. Your PIN does not
change. Once the other phone has paired, the code is consumed and the KVM goes
back to your normal PIN.

## Step by step

### 1. Prepare the KVM

- Your phone must be connected to the KVM and paired. Issue the code from the
  paired phone — the app will not send the command over an unencrypted link.
- The KVM must allow another phone to pair. If **Pairing & Security** shows
  `Paired phones: 1 of 1`, a second phone cannot pair. The pairing limit is an
  advanced, USB-only setting; see the
  [firmware guide](https://github.com/TechxArtisanStudio/Openterface_KM/wiki/One-Time-Invite-Code)
  for details.
- Visibility should be `Always`. In `Bonded` mode a whitelist blocks the new
  phone.

### 2. Issue the code

1. In KeyCmd, open **Pairing & Security**.
2. Under **One-time invite code**, tap **Issue invite code**.
3. The app shows the six-digit number in large text, plus the time it expires.
4. Use **Copy** or **Share code** to send it. The share sheet includes AirDrop,
   Messages, and any other app that accepts text.

Do this **while your phone is still connected**. If you disconnect first, the
app cannot send the command to the KVM.

### 3. On the other phone

1. Install KeyCmd (App Store link:
   [KeyCmd](https://apps.apple.com/cn/app/keycmd/id6776206628)).
2. Open iOS Settings → Bluetooth and select the KVM. Its default name is
   `KeyMod`.
3. When iOS asks for a PIN or passkey, type the **invite code** you received —
   not the permanent PIN.
4. Confirm. Pairing succeeds and the KVM is now controlled by that phone. Your
   phone is disconnected automatically.

iOS does not allow an app to fill in the system pairing dialog. The other
person must type the six digits manually, so send them the code through a
channel where they can read it.

## Testing with only one iPhone

You can verify the whole feature with a single phone. The phone acts as the
owner first, then as the guest.

1. Connect to the KVM, open **Pairing & Security**, and tap **Issue invite code**.
   Write down the six digits.
2. Go to iOS Settings → Bluetooth → `KeyMod` → **Forget This Device**. The app
   disconnects.
3. Back in KeyCmd, scan and connect again. When iOS asks for the PIN, enter the
   invite code. Pairing succeeds — the code works.
4. Forget the device once more and pair again using the **same** code. It should
   now fail, proving the code is single-use. Issue a new code to pair again.

Cleaning up: use **Reset Pairing** in the app, or hold the KVM's BOOT button for
about five seconds to restore factory settings.

## What happens when the timer runs out

The timer controls the **code**, not the Bluetooth connection.

| Situation | What happens |
| --- | --- |
| Code expires while you are connected | Your connection is **not** interrupted. The code and the share window simply stop. |
| Code expires before the other phone pairs | The other phone can no longer join through the share window. Issue a new code. |
| The other phone has connected but not paired yet | Its link stays up, but the code is invalid, so the pairing prompt falls back to the permanent PIN. Disconnect, issue a new code, and try again. |
| The other phone pairs successfully | Code is consumed immediately. Nothing else changes. |

In short, expiry will never disconnect a phone that is already connected and
working.

## Troubleshooting

**"This firmware does not support invite codes yet."**
The KVM firmware is too old. Update the firmware on the device; the app does not
need to change.

**The other phone cannot find the KVM.**
If it cannot see the device while your phone is connected, issue the invite
code, then on your phone go to iOS Settings → Bluetooth → `KeyMod` → Forget
This Device. The KVM becomes discoverable again; ask the other phone to scan.
Also confirm visibility is `Always` and that the pairing limit allows another
phone.

**"Paired phones: 1 of 1" and pairing is rejected.**
The KVM's single pairing slot is full. The pairing limit is an advanced
USB-only setting; see the
[firmware guide](https://github.com/TechxArtisanStudio/Openterface_KM/wiki/One-Time-Invite-Code).

**Pairing fails with the invite code.**
Check that you typed all six digits and that the code has not expired — the app
shows an expiration time. Once it expires, issue a new one. If the other phone
connected before the code was issued, disconnect and retry from step 1.

**I want to cancel before anyone uses the code.**
Tap **Cancel invite** in the app. The code stops working immediately.

## FAQ

**Does this reveal my permanent PIN?**
No. The other person only ever sees the temporary code. Your PIN stays as it
was.

**Can two people control the computer at the same time?**
No. This is a handover: the invited phone takes over and the previous phone is
disconnected.

**Can AirDrop send the pairing itself?**
No. AirDrop only carries the six-digit number. The actual pairing still happens
through iOS's Bluetooth settings, where the code must be typed in.

**Is the code saved anywhere?**
No. It lives in the KVM's memory only until it is used, cancelled, expires, or
the KVM is powered off. The app clears it when you disconnect.

**What if the code expires while I am still using the KVM?**
Nothing happens to your session. You only need to issue a new code the next
time you want to share.
