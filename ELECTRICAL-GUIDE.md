# Electrical Team Guide

How to record and check a robot's wiring on the web tool.

**Site:** https://team488.github.io/electrical-contract-web/ (works on a phone, tablet or laptop)

## What's yours and what's Programming's

| You edit on the web (Electrical) | Comes from the robot code (Programming) |
|---|---|
| What powers each device (PDH port, VRM output, converter) | Device names |
| Breaker size and wire gauge per port | CAN IDs and CAN bus |
| CAN daisy-chain order | DIO and PWM channels |
| Devices the code doesn't know about: radio, switch, coprocessors, converters, fans | Motor types |
| Notes | |

The code fields are read-only on the web. To change one, use **Propose change**
(see [Asking Programming for a change](#asking-programming-for-a-change)).

## Getting started

1. Open the site. Anyone can view it without logging in.
2. Pick the robot at the top:
   - **Repository**: the season's code. Use the newest one unless you're told otherwise.
   - **Robot**: Competition, 2025, 2023, Robox and so on.

   A robot tagged **older repository** is a copy from an earlier season's code. Edit the
   copy for the code that's actually running on the robot.
3. To edit, click **Log in to edit**, then enter your name and the team passcode.
   Ask a mentor for the passcode, and don't share it outside the team. You stay logged in
   on that device for 90 days.

Every change saves as soon as you leave the field or pick from a list. There's no Save
button.

## The tabs

| Tab | What it's for |
|---|---|
| **Checks** | Problems with the wiring. The red number on the tab counts the errors. Start here. |
| **CAN** | Every CAN device by bus: ID, name, motor type, chain position and what powers it. |
| **CAN chain** | The physical daisy-chain order, starting at the roboRIO or CANivore end. Use ↑ and ↓ to reorder, ✕ to remove, and **Add to end** for devices not in the chain yet. |
| **PDH** | All 24 PDH ports. Connect devices with **+ connect…**, and type the breaker (A), wire gauge (AWG) and notes. |
| **VRM** | The same for each VRM's outputs. If the robot has a VRM but none shows here, add it on **Devices & branches** with kind *VRM*. |
| **Devices & branches** | The power tree, and the list of every device. Set **Powered from** for any device, and add devices the code doesn't know about. |
| **DIO / PWM** | roboRIO digital I/O and PWM channels. Read-only except **Propose change**. |
| **Code changes** | Changes you've asked Programming for, and whether they're done. |
| **History** | Every change, with who made it and when. **Undo** puts the old values back. |

## Common jobs

**Wire a device to a PDH port.** On **PDH**, find the port and choose the device in
**+ connect…**. If it was on another port, it moves. Click **×** on a device's chip to
disconnect it.

**Add something the code doesn't know about.** On **Devices & branches**, use
**Add a device**: give it a name, pick a kind, and choose what powers it.
- *Load*: a radio, a switch, a fan, a coprocessor.
- *Converter*: a buck or boost converter, or a power module. Other devices can then be
  powered from it, which is how power branches are recorded.
- *VRM*: adds that VRM's outputs to the **VRM** tab.

**Record the CAN chain.** On **CAN chain**, follow the wire from the roboRIO (or
CANivore) and put the devices in that order. New devices from the code show under
*Not in the chain yet*.

**Fix a mistake.** On **History**, find the change and click **Undo**. Undo is itself
saved as a new change, so it can be undone too.

## Asking Programming for a change

CAN IDs, channels, names and motor types live in the robot code, so only Programming
can change them.

1. On **CAN** or **DIO / PWM**, click **Propose change** next to the device. Pick
   what to change, enter the new value and say why.
2. It shows on **Code changes** as *Open*. Tell Programming about it.
3. Programming changes the code and merges it. The web updates by itself a few
   minutes later. The header's "Java …" code shows which version of the code it's on.
4. If a CAN ID changed, someone also has to set the new ID on the device itself
   (Phoenix Tuner X for CTRE devices, REV Hardware Client for REV).
5. Programming marks the proposal *Done in Java*.

When a CAN ID or channel changes, the web treats it as a new device:
- The old device is marked *removed from code* and keeps its wiring.
- The new device keeps the PDH port that's in the code, but isn't in the CAN chain.

Move the wiring across, put the new device in the chain where the old one was, then
delete the old one on **Devices & branches**.

A device tagged **shared** is defined in code that other robots also use. Changing it
can affect those robots, and the proposal form warns you about this.

## Checks

The **Checks** tab looks for:
- more than one motor on a PDH port, or a motor sharing a port with something else
- more than one device on a VRM output
- breakers over the PDH limit: 40 A on ports 0–19, 15 A on 20–23
- wire too thin for its breaker
- duplicate CAN IDs, and CAN devices missing from the chain
- devices with no power source
- devices removed from the code
- open proposals

The tool lets you save wiring that breaks these rules, for example while you're halfway
through a rewire. Checks just tells you what's still wrong.

"Java says PDH05, wiring says PDH07" is information, not an error. Your wiring on the
web is what counts.

The wire-gauge table still needs checking against this year's game manual. Until it
has been, treat gauge warnings as a prompt to check, not as the rule.

## Before an event

Click **Print / PDF** in the header, then **Print / Save as PDF**. Keep the PDF on a
laptop or phone, because venues often have no internet. **Download .txt** gives the same
report as plain text.

## Working together

- Several people can edit at once. The page refreshes every 10 seconds.
- If someone saved the same thing just before you, you'll see their change and can
  choose **Keep theirs** or **Overwrite with mine**.
- When the robot code changes, the code fields update by themselves. Your wiring,
  breakers, chain order and notes are never overwritten.

## If something looks wrong

- **Page looks out of date:** press Ctrl+Shift+R. The first load after a quiet period
  can take a couple of seconds.
- **"Wrong passcode":** the passcode may have changed. Ask a mentor.
- **Can't click anything:** you're not logged in. Use **Log in to edit**.
- **A device is missing:** check *Not on this robot* at the bottom of the **CAN** tab.
  The code may have that mechanism turned off for this robot. If it should be there,
  ask Programming.
- **Anything else:** ask a programming mentor. [HANDOFF.md](HANDOFF.md) has the
  technical details.
