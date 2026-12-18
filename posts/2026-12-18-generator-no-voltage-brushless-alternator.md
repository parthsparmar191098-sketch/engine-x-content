---
title: Generator Running but No Voltage? How to Fault-Find a Brushless Alternator
date: 2026-12-18
category: field-notes
summary: When a genset runs but gives no voltage, the fault is almost always in the excitation chain: residual magnetism, the AVR, the exciter or the six rotating diodes. Here is the order to check them in.
seo_title: Generator Running, No Voltage? Brushless Alternator Checks
seo_description: Why a running generator gives no voltage: residual magnetism, AVR, exciter and rotating diode faults, and the order to test them on a brushless alternator.
image: assets/2026-12-18-alternator-excitation.svg
image_alt: Diagram of the excitation chain of a brushless alternator, from the AVR to the exciter stator, the exciter rotor, six rotating diodes and the main field coils on the rotor, with the output voltage fed back to the AVR, and the fault to check at each step
image_credit: Diagram: Engine-X
model: alternator
keywords: generator running but no voltage, brushless alternator no output, how to test rotating diodes on a generator, flashing the field on a generator, alternator lost residual magnetism
tldr: A brushless alternator that runs but gives no voltage has lost its field somewhere in the chain AVR → exciter → rotating diodes → main field, so check residual voltage first, then separately excite it, then test the diodes and varistor.
takeaways:
- No output voltage means no rotor field: the fault is in the excitation chain, not the main stator, in most cases.
- A self-excited alternator starts from residual magnetism; after months idle it can lose it and need its field flashed.
- Separate excitation with a 12 V battery tells you whether the AVR or the machine is at fault.
- Each rotating diode should read low one way and very high the other; a surge suppressor that reads the same both ways has failed.
- Check winding insulation with a 500 V megger: above 5 MΩ to earth before running.
faq:
- Why is my generator running but not producing voltage? | Usually because the rotor field is missing. The common causes are lost residual magnetism, a failed AVR, an open exciter winding, or a shorted or open rotating diode or surge suppressor.
- How do you flash the field on a brushless generator? | With the set stopped and following the maker's manual, you briefly connect a 12 V DC battery across the exciter field leads, observing polarity, to restore residual magnetism; then reconnect the AVR and start again.
- How do you test the rotating diodes on an alternator? | Disconnect one end of each diode and measure it both ways with a meter. A good diode reads low resistance one way and very high resistance the other; a reading the same both ways means it has failed.
- What does the varistor do on a generator rectifier? | The varistor (surge suppressor) clamps voltage spikes across the rotating rectifier so they cannot destroy the diodes. If it reads open or short in both directions, replace it.
sources:
- Generator Source — The technician's guide to excitation troubleshooting | https://generatorsource.com/generator-service/the-technicians-guide-to-excitation-troubleshooting/
- US Army TM 55-1930-209-14P — Voltage balance and rotating rectifier checks (diode and surge suppressor resistance) | https://waterstorage.tpub.com/TM-55-1930-209-14P-9-4/css/TM-55-1930-209-14P-9-4_791.htm
- Kohler generator service manual — Separate excitation test | https://www.manualslib.com/manual/2114354/Kohler-7-5eor.html?page=40
- Stamford UCI/UCM 224 and 274 installation, service and maintenance manual (insulation test, 5 MΩ, space heaters) | https://manualmachine.com/stamford/ucm224/22224432-installation--maintenance-manual
- Stamford UCI274D technical data sheet (exciter stator 20 Ω, AVR options) | https://www.slideshare.net/slideshow/uci274-d/7710783
- Engine-X — Alternator 3D model | https://engx3d.com/3d-models/alternator
---
A brushless alternator that runs at speed but gives no voltage has almost always lost its rotor field. The main stator is rarely the culprit; the fault sits somewhere in the excitation chain that makes the field: residual magnetism, the AVR, the exciter, the rotating diodes or the main field coils. Checking them in that order finds most faults quickly.

The checks below follow the excitation chain of a typical 4-pole genset alternator, the same machine as the [Engine-X 3D alternator](https://engx3d.com/alternator), where you can turn on X-ray and see each part named here.

## How does a brushless alternator make its field?

A brushless alternator makes its rotor field on the shaft itself, with no brushes or slip rings. The excitation chain has five links:

1. **AVR.** The automatic voltage regulator senses the output voltage and sends a controlled DC current to the exciter stator.
2. **Exciter stator.** A small fixed electromagnet at the non-drive end. On a 100 kVA class machine its winding is around [20 Ω](https://www.slideshare.net/slideshow/uci274-d/7710783), so it needs only a few amps.
3. **Exciter rotor.** A three-phase winding on the main shaft that generates AC as it turns inside the exciter field.
4. **Rotating rectifier.** Six diodes on the shaft turn that AC into DC; a surge suppressor (varistor) across them clamps voltage spikes.
5. **Main field.** The DC flows into the field coils on the rotor poles, and the spinning poles induce the three-phase output in the stator.

A break anywhere in this chain removes the field, and with no field the stator has nothing to induce voltage from. That is why "no voltage" is an excitation problem first.

## Why does an alternator lose residual magnetism?

An alternator loses residual magnetism when it stands idle for a long time: the small magnetism left in the iron of the exciter and rotor fades over months, and moisture speeds the loss, as the [Generator Source excitation guide](https://generatorsource.com/generator-service/the-technicians-guide-to-excitation-troubleshooting/) explains. A self-excited (shunt) alternator needs that leftover magnetism to start.

When the set starts, residual magnetism gives a few volts, the AVR uses them to feed the exciter, and the voltage builds up. Without it there is nothing to build from. The symptom is an engine running at normal speed with the voltmeter reading zero or only a few volts.

The cure is called flashing the field: with the set stopped, a 12 V DC battery is connected briefly across the exciter field leads, observing polarity, to put magnetism back into the iron. Always follow the alternator maker's manual for the exact leads and time, and disconnect the AVR first so the battery cannot damage it. Anti-condensation space heaters, which the [Stamford manual](https://manualmachine.com/stamford/ucm224/22224432-installation--maintenance-manual) recommends during storage and standby, also help keep the windings dry.

## How do you tell if the AVR or the alternator is faulty?

A separate excitation test splits the fault between the AVR and the machine.

With the AVR disconnected, a battery feeds the exciter field directly through a fuse and an ammeter while the set runs at rated speed. The [Kohler service manual](https://www.manualslib.com/manual/2114354/Kohler-7-5eor.html?page=40) gets the expected current by dividing battery voltage by the cold exciter field resistance; on a 20 Ω exciter a 12 V battery gives about 0.6 A.

| Result with separate excitation | What it points to |
|---|---|
| Normal, balanced output voltage | The machine is healthy: suspect the AVR, its fuse, sensing leads or settings |
| Low but balanced voltage | Rotating diode, varistor or main field fault |
| Unbalanced voltage between phases | Main stator winding or its connections |
| No voltage at all | Exciter winding open, or a broken lead to the rotating rectifier |

If the alternator builds normal voltage on the battery, the machine is fine and the AVR side needs attention.

## How do you test rotating diodes and the varistor?

Rotating diodes are tested one at a time with one end disconnected. Measured both ways, a healthy diode reads a low resistance forward and a very high one in reverse; per the [US Army TM 55-1930-209-14P](https://waterstorage.tpub.com/TM-55-1930-209-14P-9-4/css/TM-55-1930-209-14P-9-4_791.htm) rectifier checks, a faulty diode reads either open or short in both directions.

The surge suppressor is checked the same way. The same manual gives a rough guide of over 500 Ω one way and above 10 kΩ the other, though readings vary with the meter. A varistor that reads open or short in both directions has failed.

A shorted diode usually shows as voltage that collapses when load is added, with the exciter running hot because the AVR keeps driving it harder. One failed diode often means the others were stressed too, and several service manuals advise replacing the whole diode set rather than a single diode.

## What else should you check before restarting?

- **Insulation resistance.** Test each output lead to earth with a 500 V megger, AVR disconnected. The Stamford manual asks for more than 5 MΩ; below that, dry the windings out before running.
- **Engine speed.** Frequency and voltage both depend on speed. A 4-pole, 50 Hz alternator must run at 1,500 rpm; a slow engine gives low voltage that looks like an excitation fault.
- **Connections.** Loose exciter leads at the rectifier hub or a broken AVR sensing lead give the same symptom as a failed part.

Reading the rating plate first saves time on every one of these checks; the [motor nameplate guide](https://engx3d.com/blog/posts/2026-11-14-how-to-read-a-motor-nameplate.html) covers the same ideas of rated voltage, current and insulation class from the motor side. And for how the stator, rotor and field differ from a motor, see the [induction motor guide](https://engx3d.com/induction-motor).

## The engineering takeaway

A brushless alternator that runs but gives no voltage has lost its field, so follow the chain that makes it: residual magnetism, AVR, exciter, rotating diodes, main field. Check residual voltage, separately excite the machine to split AVR from alternator, then test the six diodes and the varistor one by one. Done in that order, most "dead generator" faults can be found without pulling the alternator off the engine.
