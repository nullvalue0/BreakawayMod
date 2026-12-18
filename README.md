# Breakaway

**Wireless mod for original Xbox controllers (Duke and Controller S).**

This repository is the home for Breakaway's help documentation, firmware downloads and issue reporting. Everything here describes the **rev 2** hardware and the firmware that ships with it.

Product page and ordering: [RetroDisks on SmallRun](https://smallrun.net/shop/retrodisks) · Build log: [Breakaway: Cutting the cord on the OG Xbox controller](https://smallrun.net/blog/nullvalue/breakaway-wireless-controller-mod-original-xbox)

<!-- Internal notes for Aron are in HTML comments like this one. They do not
     render on GitHub. Each one marks something to confirm before this goes
     public. Search for "CONFIRM". -->

## Contents

1. [What Breakaway is](#what-breakaway-is)
2. [What's in the box](#whats-in-the-box)
3. [Before you start](#before-you-start)
4. [Installation: Duke](#installation-duke)
5. [Installation: Controller S](#installation-controller-s)
6. [The dongle](#the-dongle)
7. [First power-up and pairing](#first-power-up-and-pairing)
8. [LED quick reference](#led-quick-reference)
9. [Status LEDs](#status-leds)
10. [Controller shortcuts](#controller-shortcuts)
11. [The config page](#the-config-page)
12. [Calibration, tuning and controller health](#calibration-tuning-and-controller-health)
13. [Bluetooth mode](#bluetooth-mode)
14. [Battery, charging and sleep](#battery-charging-and-sleep)
15. [Firmware updates](#firmware-updates)
16. [Enclosure files](#enclosure-files)
17. [Troubleshooting](#troubleshooting)
18. [Reversing the mod](#reversing-the-mod)
19. [Specifications](#specifications)
20. [Reporting a problem](#reporting-a-problem)

---

## What Breakaway is

Breakaway makes an original Xbox controller wireless while keeping the original controller. Two boards do the work:

- **The pack** mounts on the controller in place of the Memory Unit retainer, under a printed dome. It holds a LiPo cell, charges over USB-C, and acts as the console as far as the controller is concerned: it powers the controller, enumerates it over USB and reads it every 4 ms.
- **The dongle** plugs into a controller port on the console using a real breakaway-cable plug. To the console it is a wired Duke, byte for byte, so it works on an unmodified Xbox with no softmod, drivers or console changes.

Between them is a purpose-built 2.4 GHz link (ESP-NOW), not Bluetooth. The pack sends the complete controller state 250 times a second, including the full pressure value of all six analog face buttons, and rumble goes back the other way. Up to four pack/dongle pairs can play at once. The pack can also act as a Bluetooth gamepad for a PC, Mac, Android or Linux device (see [Bluetooth mode](#bluetooth-mode)).

The controller's own cable is cut and its four wires land in a screw terminal inside the pack. No soldering, nothing touches the controller's circuit board, and the mod is reversible with a replacement cable.

## What's in the box

**DIY kit**

- Pack, assembled and tested, in its printed dome, LiPo cell installed
- Dongle, assembled and tested, breakaway plug mounted, in its printed enclosure
- The pack and dongle come pre-paired to each other

**Pre-modded controller**

- A genuine Microsoft Duke or Controller S, refurbished, with the pack installed, paired to its dongle and tested end to end on a real Xbox. Skip to [First power-up and pairing](#first-power-up-and-pairing).
- Refurbishment: the shell, buttons, thumbsticks and button membrane are disassembled and washed; the mainboard is cleaned with isopropyl alcohol and the stick and trigger potentiometers with contact cleaner to restore their full range. Worn Controller S thumbsticks are replaced with new aftermarket parts that are virtually identical to the originals. No replacement thumbsticks exist for the Duke, so only Dukes with good original sticks are sold. These are 20-year-old controllers, so expect minor scuffs; nothing with cracks or noticeable damage is sold.
- Each pre-modded controller is **calibrated on the bench** before it ships. The calibration lives in the pack. **Restore defaults** on the Controller health card clears it; if you ever do that, redo it with **Capture center** and **Use as range** (see [Calibration, tuning and controller health](#calibration-tuning-and-controller-health)).

You must supply your own USB charger and USB-C cable for charging. The pack charges at up to 1 A, so any 5 V USB charger rated 1 A or more is ideal; a typical phone charger qualifies.

## Before you start

**Tools**

- Phillips screwdriver for the controller shell
- Wire cutters
- Wire stripper that goes down to 28 AWG (the red and black power wires are heavier, about 24 to 26 AWG; the green and white data wires are thinner, about 28 AWG)
- Small flat-blade (jeweler's) screwdriver for the screw terminal
- Electrical tape for strain relief

**Read this first**

- The install is solderless. Neither controller has a pluggable cable connector; the cable is soldered to the mainboard, which is why it is cut rather than unplugged. Cutting it is the only step that cannot be undone with a screwdriver, and even that is reversible with a replacement cable and a soldering iron (see [Reversing the mod](#reversing-the-mod)).
- The pack contains a lithium-polymer cell. Do not puncture, crush or short it, and keep the pack away from heat. Charge with an ordinary USB-C phone charger.
- The pack occupies both memory unit bays. A modded controller cannot take a memory unit or a communicator.
- Verified on genuine Microsoft Dukes and Controller S's. Third-party and clone pads are untested and unlikely to fit or work.

## Installation: Duke

The final installation guide and video are being produced and will be released before the first orders ship. Until then the prototype videos show the same procedure: *Breakaway Prototype Installation for Duke* and *Breakaway Prototype Installation for Controller S*. <!-- TODO: link both videos -->

<!-- CONFIRM: screw count and whether any screw is under the label on the Duke. -->
<!-- CONFIRM: cable routing. The product page says cut 2 in outside the body
     (used below; DESIGN-NOTES had 10-15 cm). The enclosure's rear channel
     (rc_*) brings the stub in from the cable-exit side under the hood. Adjust
     step 7 to match the install video. -->

1. **Open the controller.** Remove the Phillips screws from the underside and separate the halves. Note how the cable's strain-relief grommet sits in the shell's cable notch.
2. **Unclip the Memory Unit retainer.** It is the plastic piece with the two memory unit slots. It just unclips. The pack takes its place. Keep it in case you ever reverse the mod.
3. **Cut the cable.** Cut the controller cable about 5 cm (2 in) outside the controller body. Lift the grommet out of the shell's cable notch; the short stub stays attached to the controller's mainboard. Put the long piece with the breakaway plug aside.
4. **Prepare the stub.** Strip about 30 mm of the outer jacket and shielding. Five wires come out. Fold the braided shield and the bare drain wire back and tape them flush. Cut off the **yellow** wire (VSYNC, not needed). You are left with **red, green, white and black**. Strip 5 mm from each and fold the stranded ends double so they grip in the terminal. This matters most for the thin green and white wires, which are below the terminal's 26 AWG minimum on their own.
5. **Wire the screw terminal.** The 4-position terminal (J3) inside the pack is labeled **B G W R**. Looking at the terminal with the label reading left to right, land the wires in this order:

   | Label | Wire |
   |---|---|
   | B | Black (GND) |
   | G | **Green** |
   | W | **White** |
   | R | Red (5 V) |

   Each wire goes in the opening next to its letter. Tighten each screw firmly and tug-test every wire.
6. **Strain-relieve the stub.** Wrap a few turns of electrical tape around the stub where it turns up toward the pack, so that flexing never reaches the factory solder joints on the controller board.
7. **Seat the pack.** The pack's flange goes where the memory unit insert was: it fits from inside the top shell, with the flange captured under the shell at the parting line, and the dome rising through the opening. The hood at the rear of the dome covers the shell's old cable notch. The cable stub enters the pack through the channel under that hood. Check that the stub is not pinched anywhere.
8. **Close the controller.** Refit the top shell and screws.
9. **Test before you put the screwdriver away.** Go to [First power-up and pairing](#first-power-up-and-pairing). If the pack's LED triple-blinks, the controller is not enumerating: open it back up and check the terminal order and that every wire is gripped.

## Installation: Controller S

The procedure is the same as the Duke's with these differences:

- The S pack body fits the S's memory unit opening, which is a bowed rectangle rather than the Duke's oval. It installs the same way, from inside the top shell with the flange under the shell. <!-- CONFIRM on the first rev-2 S print -->
- The S shell's cable notch is covered by the bent cable cover at the rear of the pack instead of a hood.
- The S pack uses a smaller 1,500 mAh cell, the largest that fits, so expect about 4 hours of runtime.
- The S's PAIR button pokes through the hole in the top of the dome and is pressed with a fingertip.
- One of the S's shell screws is under the label on the underside. <!-- CONFIRM -->

## The dongle

- Plug the dongle into any controller port. The port decides the player number; the pack and dongle do not.
- The enclosure hangs upward from the port and clears the DVD tray.
- The dongle is powered by the console. There is no battery and nothing to charge.
- The small plunger in the lid is the PAIR button. The window beside it is the status LED.
- The dongle raises its own config page for firmware updates; see [The config page](#the-config-page).

Bench check if a dongle ever stops enumerating: with the dongle seated and the console off, the plug's D+ and D− (Green & White) contacts should each read roughly 15 kΩ to ground (black). That is the console's own pull-down, and it proves both data contacts are making contact in the port.

## First power-up and pairing

1. Plug the dongle into the console and turn the console on.
2. Press the pack's PAIR button once if its LED is off. The pack sleeps when it has nothing to do, and PAIR wakes it.
3. Within a few seconds both LEDs should go **solid**: the pack and dongle are linked and the console sees a controller.

**Pairing a new combination** (a replacement pack or dongle, or a fresh set): a pack and dongle that have never been paired find each other on their own. Power both up and they pair within about 30 seconds, retrying until they do. If you have several unpaired sets, power up **one set at a time** so they cannot cross-pair.

**Re-pairing a board that is already paired to something:** a paired board never pairs on its own, so a neighbor's dongle cannot steal it. Hold PAIR for 5 seconds on each board that was paired to something else; both LEDs blink fast while searching and go solid when done.

**Forget a pairing:** hold PAIR for 5 seconds. The board drops its stored partner, tells that partner to do the same if it is in reach, and starts searching for a new one.

**Short press:** on the pack a short press of PAIR is the battery check (see [Status LEDs](#status-leds)); on the dongle it does nothing. Neither changes the pairing.

**Several players:** each pack/dongle pair is an independent link. Pair each set on its own, then plug the dongles into whichever ports you like.

## LED quick reference

**Controller pack**

| You see | It means |
|---|---|
| Solid blue | Connected and ready to play |
| Fast blinking blue | Looking for its dongle |
| Slow blinking blue (once a second) | Lost the dongle: console off or out of range |
| Three blue blinks, pause | Pack cannot see the controller: check the wiring |
| Two red blinks, pause | Battery low |
| Five red blinks, then off | Battery empty: charge it |
| Amber | Charging |
| Green | Fully charged |
| Off | Asleep: press PAIR to wake |

Press PAIR briefly for a 2-second battery check: green = good, amber = getting low, red = charge soon.

**Dongle** (green light)

| You see | It means |
|---|---|
| Solid | Connected and ready to play |
| Fast blinking | Looking for its pack |
| Slow blinking (once a second) | Lost the pack: asleep, flat or out of range |
| Three short blinks, pause | Pack cannot see the controller |
| Two short blinks, pause | Pack battery low |
| Two long blinks, pause | Console is not talking to the dongle: wait for the dashboard, then reseat it |
| Off | No power: console is off |

More detail is in [Status LEDs](#status-leds); fixes are in [Troubleshooting](#troubleshooting).

## Status LEDs

The pack's LED is an RGB light in the top of the dome. The dongle's is a single green light in its lid. On the pack, read the two things separately: **the blink pattern is the link, the color is the power.**

**Blink patterns (both boards)**

| Pattern | Meaning |
|---|---|
| Solid | Linked. The console sees the controller. |
| Fast blink (5 per second) | Searching for a partner (pairing). |
| One short blink every second | Link lost. The dongle is reporting a centered, idle controller to the console. |
| Three short blinks, pause | **No controller** on the pack's USB. Check the screw terminal. The pack shows it whenever it is awake; the dongle shows it while linked. |
| Two short blinks every 2 seconds | Low battery. Shown on both boards, so you can see it on the front of the console. |
| Two **long** blinks, pause (dongle only) | The dongle has power but the console is not talking to it. See [Troubleshooting](#dongle-shows-two-long-blinks). |
| Five blinks, then off (pack only) | Battery empty. The pack has shut down to protect the cell. Charge it. |
| Off | Asleep (pack) or unpowered (dongle). Press PAIR to wake the pack. |

**Pack colors**

| Color | Meaning |
|---|---|
| Blue | Normal, running from the battery. |
| Red | Low battery (the double blink), or the five blinks before shutdown. |
| Amber | Charger attached, charging. |
| Green | Charger attached, charge complete. |
| Magenta, blinking | Controller self-test running. Solid green afterwards = pass, solid red = fail. |

The pattern keeps running while the pack charges, in the charge color. A linked pack on the charger is solid amber; one with no dongle in reach blinks amber. The pack stays awake for as long as the charger is attached, so the charge color is always visible.

**Still amber after several hours?** The controller stays powered while it charges, which can stop the charger from ever reporting "complete". From firmware 0.2.108 the pack also turns green once the cell has sat near full voltage for an hour. On older firmware the light can stay amber on a full cell: after about 4 hours on a 1 A charger, treat it as charged, and [update the firmware](#firmware-updates). To check the level at any time, unplug the pack and short-press PAIR.

**Battery check:** short-press PAIR on the pack at any time. The LED goes solid for 2 seconds in the battery's color, then returns to what it was doing: **green** above 50 %, **amber** 20 to 50 %, **red** below 20 %. On the charger it shows the charge color instead. The press changes nothing else.

**Which pattern wins:** on the pack, no-controller beats every link pattern, because a miswired terminal would otherwise look exactly like a working link. On the dongle, the two long blinks beat everything, because nothing can work without the console.

## Controller shortcuts

Hold each combination for **3 seconds**. The controller confirms with rumble pulses.

| Action | Hold | Confirmation |
|---|---|---|
| Rumble on | LT + RT + Black + D-pad Up | 2 short |
| Rumble off | LT + RT + Black + D-pad Down | 1 short |
| Open the pack's config page (again to close it, firmware 0.2.109+) | LT + RT + Black + D-pad Left | 3 short = on, 1 short = off |
| Open the dongle's config page | LT + RT + Black + D-pad Right | 4 short (1 long = dongle not reachable) |
| Switch to Bluetooth mode | LT + RT + White + D-pad Up | 2 long, then the pack restarts |
| Switch back to the Xbox dongle | LT + RT + White + D-pad Down | 3 long, then the pack restarts |
| Controller self-test | LT + RT + White + D-pad Left | LED blinks magenta |
| Sleep | Back + Start | 1 long |

The combos always read the physical buttons, so a button remap can never move them.

## The config page

Every setting lives on a web page served by the pack itself. No app, no internet connection and no account.

1. Hold **LT + RT + Black + D-pad Left** for 3 seconds. The controller buzzes three times.
2. On your phone or laptop, join the open Wi-Fi network **Breakaway-Controller-XXXX** (the last four characters are unique to your pack).
3. The page opens on its own, like a hotel sign-in screen. If it does not, open **http://192.168.4.1** in your browser.

The hotspot turns itself off after 5 minutes without activity, from the **Turn hotspot off** button, or (firmware 0.2.109 and later) when you hold the same combo again: one buzz means it is off. On older firmware, holding the combo again keeps the hotspot on. You can keep playing while the page is open; the link keeps streaming.

**What is on the page**

- **Status**: mode, link, controller model, battery voltage and percentage, charging, temperature, channel and signal strength, sent packets and errors, packet loss, USB faults, uptime, firmware version.
- **Controller**: a live visualizer of every input, showing exactly what the console is being handed.
- **Connection**: Xbox dongle or Bluetooth gamepad mode, Bluetooth identity and name.
- **Rumble**: on/off and strength.
- **Pairing**: pair with the dongle, forget the pairing.
- **Controller health**, **Sticks & triggers**, **Button mapping**, **Power**: see the next section.
- **Battery log**: download or clear the minute-by-minute log.
- **Firmware update**: see [Firmware updates](#firmware-updates).

**The dongle's page** is raised from the controller with **LT + RT + Black + D-pad Right** (four buzzes). Join **Breakaway-Dongle-XXXX** and the same address opens. It shows the state the dongle is handing the console, pair/forget, and the firmware update.

## Calibration, tuning and controller health

Defaults are neutral: an untouched pack behaves exactly like a wired controller, with no deadzone, no rescaling, no remapping and rumble at 100 %. Everything below is opt-in, and each card has its own **Save** and **Restore defaults** that touch only that card.

**Controller health** shows the raw values from the pad before any tuning: live position, min and max since the last reset, resting offset as a percentage of full scale, trigger travel, pressure-button maxima and which digital buttons have been seen. Circle both sticks to their limits and press every button. Anything that will not reach its range, or never lights up, is worn hardware rather than the mod.

**Stick calibration**

- **Capture center** stores each stick's resting position so a drifting stick reads as centered. Let go of both sticks first; a capture taken with a stick held is ignored.
- **Use as range** rescales a worn stick that no longer reaches full travel. Press **Reset stats**, circle both sticks fully, then press it. The smaller of the two deflections on each axis becomes full scale, so the weak side still reaches the rail.
- **Restore defaults** on this card clears center and range only.

**Sticks & triggers**

- **Stick deadzone** is round, and travel outside it is stretched back over the full range, so there is no step at its edge and full deflection still works.
- **Trigger deadzone** ignores small trigger values.
- **Swap sticks** and **Invert LX / LY / RX / RY**.

**Button mapping** lets you choose which physical button drives each of the six pressure buttons (A, B, X, Y, Black, White) and each of the eight digital buttons (D-pad, Start, Back, thumb clicks).

**Rumble** strength scales game rumble only. The shortcut confirmation buzzes stay at full strength so they are always noticeable.

**Power** sets the sleep timeouts: minutes without a link and minutes without input (0 = never). Defaults are 5 and 15.

Calibration, tuning and the rumble setting apply in both Xbox and Bluetooth modes.

## Bluetooth mode

The pack can present the controller to a PC, Mac, Android or Linux device as a Bluetooth LE gamepad. The dongle is not used in this mode.

- It appears as an **Xbox Wireless Controller** (Xbox Series X|S identity by default). Windows binds its XInput driver, Steam lists it as an Xbox controller, and Android, Linux and macOS use their stock Xbox mapping. Rumble and battery level work. No drivers or software needed.
- The face buttons are digital in this mode: a standard gamepad report has nowhere to carry pressure.
- Not possible: hosts that need Bluetooth Classic, such as the Nintendo Switch. Untested: iPhone and iPad.

**Switching modes:** hold **LT + RT + White + D-pad Up** for Bluetooth (two long buzzes) or **D-pad Down** for the Xbox dongle (three long buzzes). The pack restarts in the new mode and remembers it. The Connection card on the config page does the same.

**Pairing with a device:** in Bluetooth mode the pack is discoverable whenever no host is connected (fast-blinking LED). Add **Xbox Wireless Controller** in the device's Bluetooth settings. No PIN. The LED goes solid when connected.

**PAIR button in Bluetooth mode:** short press is the battery check, as in Xbox mode; hold 5 seconds to forget every host. To switch to a different host, disconnect from the current host's Bluetooth settings (or use **Make discoverable** on the config page).

**Identity and name:** the Connection card can switch the identity to Xbox One S (a fallback for a host that only rumbles with that one; it is a plain gamepad on Windows) and can replace the stock name with a custom one. Keep the stock name unless you need to tell two packs apart: some games (Call of Duty Mobile, for one) only accept controllers named Xbox Wireless Controller. **After changing the identity or name, remove the pack from the host's Bluetooth list and pair again.** Hosts cache what they learned the first time.

## Battery, charging and sleep

- **Charging:** plug any USB-C phone charger into the pack. It charges at up to 1 A, but the controller stays powered and uses part of that, so allow 3 to 4 hours for a flat Duke cell. Putting the pack to sleep (**Back + Start**, 3 seconds) while it is plugged in charges it faster. The USB-C port is charge-only; firmware updates are wireless.
- **Runtime (Duke, 2,000 mAh cell):** about 5.5 hours with rumble off and 4.8 hours with rumble on, measured with the controller connected and streaming the whole time. The rumble-on figure is the cost of listening for rumble commands; games that rumble constantly will drain it faster, roughly 3.5 hours.
- **Runtime (Controller S, 1,500 mAh cell):** about 4 hours.
- **Low battery** shows as a double blink on both boards (red on the pack). Below the cutoff the pack shuts the controller down, blinks five times and sleeps to protect the cell. Charge it.
- **Sleep:** there is no power switch. The pack sleeps on its own after 5 minutes without a link or 15 minutes without controller input (both adjustable on the Power card), or immediately on **Back + Start** held 3 seconds. Before firmware 0.2.108, Back + Start did nothing while the config hotspot was on. Asleep, it draws microamps.
- **Wake:** press PAIR. It also wakes briefly once a day on its own to log the cell voltage, then goes straight back to sleep.
- **Battery log:** the pack records a sample every minute (voltage, temperature, link state) to its own flash. Download it as a CSV from the config page. It is the first thing to attach to a battery-related issue report.

## Firmware updates

Firmware lives in this repository's [`firmware/`](firmware/) folder. Every release is two files, one per board, with the version in the name:

| File | Board |
|---|---|
| `breakaway-controller-<version>.bin` | Pack (controller) |
| `breakaway-dongle-<version>.bin` | Dongle |

To download one, open the file on GitHub and use **Download raw file**. Each board checks the image itself before it installs, so a renamed file still works.

The version is `major.minor.build`, for example `0.2.109`. The running version is on the Status card of the config page.

**Updating the pack**

1. Download the pack file to your phone or laptop.
2. Open the pack's config page (hold LT + RT + Black + D-pad Left). On a phone, open **192.168.4.1 in your normal browser**: the automatic sign-in popup cannot pick files.
3. On the **Firmware update** card choose the file and press **Upload**.
4. The pack checks that the file is for a pack, verifies it, and reboots into it. The LED goes dark for a few seconds and comes back.

**Updating the dongle** is the same through the dongle's page: hold **LT + RT + Black + D-pad Right**, join Breakaway-Dongle-XXXX, upload the dongle file.

Each board refuses a file built for the other board. An update never touches your pairing or settings, and a failed or interrupted upload leaves the current firmware in place.

## Enclosure files

The pack's printed parts are in this repository's [`enclosure/`](enclosure/) folder as STL files, for a replacement or your own print. Each controller has two parts: the **body**, the dome that sits in place of the Memory Unit retainer, and the **cradle**, the carrier inside it that holds the board and the cell.

| File | Controller | Part |
|---|---|---|
| `duke-pack-body.stl` | Duke | Dome |
| `duke-pack-cradle.stl` | Duke | Board and cell carrier |
| `controller-s-pack-body.stl` | Controller S | Dome |
| `controller-s-pack-cradle.stl` | Controller S | Board and cell carrier |

These are the rev 2 parts, matched to the rev 2 pack board: M2 screw bosses, the USB-C shaft centered on the edge, and the PAIR plunger and LED holes in the dome top. The Duke and Controller S parts are not interchangeable. The production parts are printed in black resin and sanded; the body has no flat face, so print it dome-up on supports under the flange or crest-down in a bowl of supports. Download a file the same way as firmware: open it on GitHub and use **Download raw file**. Print notes are in the folder's [README](enclosure/README.md).

<!-- CONFIRM: the rev-2 enclosure sync (2026-10-06/07) was unprinted as of
     the design notes. Replace the STLs once a print confirms fit. -->

## Troubleshooting

Start with the LEDs. Look at the pack and the dongle, find the pattern in [Status LEDs](#status-leds), then follow the matching procedure below.

| Pack LED | Dongle LED | Go to |
|---|---|---|
| Solid | Solid | [Linked but nothing responds](#both-leds-solid-but-nothing-responds) |
| Three blinks | Three blinks, or anything | [Three blinks](#three-blinks-no-controller) |
| Fast blink | Any | [Fast blink that never goes solid](#fast-blink-that-never-goes-solid) |
| One blink a second | Any | [One blink a second](#one-blink-a-second-link-lost) |
| Any | Two long blinks | [Dongle shows two long blinks](#dongle-shows-two-long-blinks) |
| Any | Off/Nothing | [Dongle LED is off](#dongle-led-is-off) |
| Off/Nothing | Any | [Pack LED is off](#pack-led-is-off) |
| Red double blink | Double blink | [Low battery](#low-battery) |
| Wrong or missing color | | [Checking the pack's LED](#checking-the-packs-led) |

### Three blinks: no controller

The pack is awake but does not see the controller on its USB. On a pre-modded controller this should never appear; contact us. On a kit:

1. Open the controller and check the screw terminal against the legend printed beside it: **B G W R, left to right: black, green, white, red.**
2. Tug-test every wire. The thin white and green wires must be folded double to grip.
3. Check that no stray strand bridges two terminals and that the shield and yellow wire are taped back.
4. The pack retries on its own every 6 to 7 seconds, so a good connection clears the code within about 10 seconds. There is no need to restart it.
5. Still three blinks with everything gripped? **Swap white and green** and wait 10 seconds.
6. Still nothing: the controller itself may be at fault. Did it work on its cable before the cut?

### Fast blink that never goes solid

The board is searching for a partner.

1. Make sure the dongle is plugged in and the console is on. Wait 30 seconds.
2. Look at the dongle. If it is solid or blinking once a second, it is paired to a different pack. Hold its PAIR for 5 seconds to make it forget; it then fast-blinks and the two pair within a few seconds.
3. If other unpaired Breakaway sets are powered nearby, turn them off so they cannot cross-pair.
4. If the pack is in Bluetooth mode it fast-blinks until a Bluetooth host connects, and it ignores the dongle. Hold **LT + RT + White + D-pad Down** for 3 seconds to return to the dongle (three long buzzes).

### One blink a second: link lost

The board knows its partner and cannot hear it.

1. Check that the console is on and the dongle is seated. Walk back into range.
2. If only the dongle blinks, the pack is asleep or flat: press PAIR on the pack.
3. If both blink within a meter of each other, hold PAIR for 5 seconds on either board. Both forget the pairing and re-pair on their own.
4. Still stuck: unplug the dongle for a few seconds, and put the pack to sleep (Back + Start, 3 seconds) and wake it with PAIR.

### Dongle shows two long blinks

The dongle has power but the console has not talked to it.

1. **Wait for the dashboard.** An Xbox only starts its controller ports once the dashboard or a game is running, about 10 seconds after power-on and half a minute or more on a console with a large hard drive. The dongle is deaf until then, exactly like a wired controller.
2. Unplug the dongle and plug it back in, firmly.
3. Try another controller port, and try a wired controller in the same port.
4. With the console off and the dongle seated, measure the plug's two data contacts to ground: each should read about 15 kΩ (see [The dongle](#the-dongle)). A much higher reading on either means that contact is not reaching the console.
5. If the port works with a wired controller and the dongle still shows the code, open an issue.

### Dongle LED is off

The dongle has no power. Check that the console is on, reseat the dongle and try another port. The ports are powered whenever the console is on.

### Pack LED is off

1. Press PAIR. The pack sleeps after 5 minutes without a link or 15 minutes without input.
2. No light: plug in a charger. The LED should come on amber within a second or two.
3. Amber on the charger but off again as soon as it is unplugged: the cell was empty. Leave it charging for at least 30 minutes.
4. No light even on the charger, but the controller works in a game: the LED itself has failed. See [Checking the pack's LED](#checking-the-packs-led).
5. No light and no function on a known-good charger and cable, on a kit: unplug the charger, open the controller and take all four wires out of the screw terminal, keeping the bare ends apart. Press PAIR again. The LED works with no controller attached (three blinks is normal then), so if it lights now, the wiring is shorted: look for stray strands and redo the terminal in the order **B G W R**.
6. Still no light, or a pre-modded controller: open an issue.

### Low battery

Red double blink on the pack, double blink on the dongle. Charge the pack; you can keep playing on the charger. If it shows soon after a full charge, download the battery log from the config page and open an issue.

### Both LEDs solid but nothing responds

1. Check that the dongle is in the port the game expects (port 1 for most menus).
2. Open the pack's config page and watch the **Controller** visualizer. If it follows your inputs, the pack and controller are fine and the problem is at the console end: reseat the dongle.
3. If the visualizer does not move, put the pack to sleep (Back + Start, 3 seconds), wake it with PAIR and try again.
4. A freeze mid-game should clear on its own: the pack recovers from a USB hiccup by itself, power-cycling the controller if it has to. If one persists, note the time, download the battery log (a `usb_fault` column marks the minute) and open an issue.

### A button, trigger or stick misbehaves

1. Open the config page's **Controller health** card. It shows the raw values from the controller before any tuning. Press everything and circle both sticks.
2. A control that is wrong on the health card is worn controller hardware. A drifting or short stick can be corrected with **Capture center** and **Use as range**.
3. A control that is right on the health card but wrong in the game is a setting: use **Restore defaults** on the Sticks & triggers and Button mapping cards.
4. For a full pass/fail check, run the **Self-test** from the config page or hold **LT + RT + White + D-pad Left** for 3 seconds. The LED blinks magenta: let go of everything, then press every button, pull both triggers and circle both sticks, and answer the rumble question with A (felt both motors) or B (did not). Solid green and two buzzes = pass; solid red and one long buzz = fail, and the card lists what was missing.

<!-- CONFIRM: self-test (2026-12-07) had not run on hardware when this was
     written. Remove step 4 and the magenta row above if it does not ship. -->

### Checking the pack's LED

The LED has three colors inside it, and each can be checked in a minute:

1. **Plug in a charger.** Amber = the red and green parts both work.
2. **Unplug it and short-press PAIR.** Solid for 2 seconds in the battery's color (green on a charged pack).
3. **Leave it alone off the charger.** Blue, in whatever pattern the link is in.

If one color never appears while the others do, or the LED never lights at all but the controller plays normally, the LED has a fault. The pack is otherwise safe to use; open an issue for a replacement.

### Everything else

**The config page does not open on its own.** Open http://192.168.4.1 in a browser while joined to the Breakaway network. On some phones, mobile data must be off before the phone will use a network without internet.

**The dongle's page does not come up (one long buzz).** The pack could not reach the dongle. Make sure the link is up (solid LEDs) and try again.

**Windows or Android shows a driver error or disconnects in Bluetooth mode.** Remove the pack from the device's Bluetooth list and pair it again. Hosts cache the pack's description, and any identity or firmware change invalidates it.

**The console does not see the dongle at all.** Reseat it. If that does not help, see the resistance check in [The dongle](#the-dongle).

**Firmware upload refused.** The file is for the other board (controller file on a dongle, or the reverse), or the download is incomplete. Download it again.

## Reversing the mod

1. Open the controller and unscrew the four wires from the pack's terminal.
2. Lift the pack out and clip the original Memory Unit retainer back in.
3. Fit a replacement controller cable. Replacement cables are inexpensive and widely available, but the controller has no cable connector: fitting one means desoldering the factory stub from the mainboard and soldering the replacement in its place, so this is a job for someone comfortable with a soldering iron. The install never touches those joints, which keeps this option open.

## Specifications

| | |
|---|---|
| Supported controllers | Original Xbox Duke, Controller S (genuine Microsoft) |
| Console | Original Xbox, unmodified, any controller port |
| Radio link | 2.4 GHz ESP-NOW, 250 Hz full-state streaming, paired unicast |
| Players | Up to 4 pack/dongle pairs at once |
| Pack | ESP32-S3 (USB host), rev 2 board: USB-C charging at 1 A, RGB status LED, single PAIR button beside the USB-C, no power switch, low-quiescent power tree |
| Pack battery | Duke: 2,000 mAh 103450 LiPo · Controller S: 1,500 mAh 103443 LiPo |
| Runtime (Duke) | ~5.5 h rumble off · ~4.8 h rumble on · ~3.5 h rumble-heavy |
| Runtime (Controller S) | ~4 h |
| Sleep | Automatic after 5 min without a link or 15 min without input (adjustable); microamp standby; PAIR wakes |
| Dongle | ESP32-S3 (USB device, XID), powered by the console, PAIR plunger and status LED in the lid |
| Controller connection | Cut cable into a 4-position screw terminal (26 to 18 AWG), no soldering |
| Bluetooth mode | Bluetooth LE gamepad, Xbox Wireless Controller identity (Series X\|S or One S), rumble, battery level, 7.5 ms connection interval |
| Configuration | Web page over the pack's own hotspot, no app |
| Firmware updates | Over the air, both boards, from the config page |
| Enclosures | 3D printed in black resin, sanded |

## Reporting a problem

Open an issue on this repository's [Issues](../../issues) page. The more of this you include, the faster it gets fixed:

- Which board (pack or dongle), and whether the controller is a Duke or a Controller S
- Firmware version of both boards (Status card on each config page)
- What the LEDs were doing
- Exactly what you did and what happened, and whether it happens every time
- For battery, sleep or freeze problems: the battery log CSV from the pack's config page
- For Bluetooth problems: the host (Windows / Android / macOS / Linux and version) and whether you removed and re-paired the pack after the last firmware update

Feature requests are welcome in the same place.
