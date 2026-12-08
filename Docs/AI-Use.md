# Use of artificial intelligence in ERA's development

**Student Engineers · WRO Future Engineers 2026**

This page explains how we used an AI assistant during development, what it did, what we did, and why. We publish it so judges and other teams can see exactly how our solution was made.

## What the rules say

The WRO Future Engineers 2026 General Rules do not mention artificial intelligence by name. These are the rules that apply to how a solution is made:

- **Rule 3.3:** "Coding of the vehicle and its construction (if applicable) may be done only by the team." This applies to the competition day and to the preparation.
- **"Learning is most important":** "Teachers, parents, or other adults can help, guide, and inspire the team, but are not allowed to build or code/program the robot."
- **Rule 3.7:** the vehicle's control program must be the team's own work.
- **Rules 3.8 and 3.9:** judges may interview a team about its vehicle and program when there is a question about rules 3.3 or 3.7.

Because the rules do not address AI tools directly, we describe our use in full here, and we are confirming with our organizer, WRO Puerto Rico, how the rules apply to it before the competition.

## Summary

| Part of the project | Who did it |
| --- | --- |
| Vehicle design and construction | The team |
| Open Challenge program | The team |
| Obstacle Challenge program, first version | The team |
| Obstacle Challenge program, later versions | The AI revised and extended the team's program substantially, based on the team's test reports |
| Real-track testing, measurements, photos | The team |
| Choice of which versions to keep | The team |
| Testing tools (emulator, logger, layout generator) | The AI |
| This documentation | The team, with help from the AI |

## Tool used

- **Claude** (by Anthropic), used through **Claude Code**, an AI assistant that reads and writes files and runs commands on our computer.
- Period of use: late November to December 2026.

## What the team did

- Designed and built ERA: the chassis, steering, drive and sensor mounting. We kept the hardware unchanged during the AI-assisted work.
- Wrote all of the Open Challenge programs (see the published screenshots in [`Code/SPIKE Prime`](../Code/SPIKE%20Prime/README.md), March to November 2026).
- Wrote the first version of the Obstacle Challenge program.
- Set up every test on the real track, ran the robot, watched each run and reported what happened, for example which pillar was touched and when.
- Took the measurements and photos the tests needed: sensor positions, pillar offsets and wall distances.
- Decided which versions to keep, rejected versions that failed on the real track, and chose the final version.
- Managed the competition preparation, the repository and the engineering journal.

## What the AI did

We list this plainly so nobody has to guess:

1. **Improved the Obstacle Challenge program a lot.** Starting from our first version, the AI wrote many revised versions. Much of the current obstacle logic was written by the AI: reading the pillar color, lining up on a pillar, passing on the correct side, the corner turns, and remembering the pillar positions for laps 2 and 3. Each version was a response to a problem we found and reported on the real track.
2. **Built software tools:**
   - a converter that turns a text version of the program into LEGO SPIKE Word Blocks and Python;
   - a computer emulator of the robot and track, so a change could be tried on many layouts before running it on the robot;
   - a web page that records the robot's sensors over Bluetooth while it drives;
   - a random layout generator that follows the 2026 pillar-placement rules.
3. **Analyzed our test logs** after each run and proposed the cause of each failure.
4. **Designed measurement tests** that we ran on the robot: sensor sweeps, a steering line-up test and a wheel-distance test.
5. **Wrote an experimental Open Challenge version** that turns corners without stopping. This is not part of our own Open Challenge program.
6. **Helped write this documentation.**

## Why we used it

- **Time:** our Obstacle Challenge program was not yet reliable close to the event, and we had limited time on the track.
- **Debugging:** the robot's failures were hard to explain by watching. Recording every sensor reading and analyzing it showed causes we could not see. For example, the front distance sensor leans about 5° to the left and only sees a pillar within about 2 cm of straight ahead, and the robot's distance count was 15 to 18 cm off after some maneuvers.
- **Testing without the track:** the emulator let us try a change on hundreds of random layouts in minutes, instead of a few runs per day on the real mat.

## What we learned from it

- A simulation is only useful when it is checked against real measurements. Several early fixes worked in the emulator and failed on the robot until the emulator was calibrated with our own measurements.
- Our sensors have limits that no program can remove. The color sensor must be within about 10 cm of a pillar, so the first lap of the Obstacle Challenge is slow; laps 2 and 3 are faster because the robot remembers the pillars.
- Recording data on every run and changing one thing at a time made our decisions faster and more reliable.

## Resumen en español

Usamos el asistente de IA **Claude** (de Anthropic) entre finales de noviembre y diciembre de 2026. El equipo diseñó y construyó ERA, programó todo el desafío abierto y escribió la primera versión del programa de obstáculos. La IA mejoró y amplió mucho ese programa de obstáculos a partir de nuestras pruebas en la pista, creó herramientas de prueba (emulador, registro de sensores y generador de pistas), analizó los registros y nos ayudó con esta documentación. El equipo hizo todas las pruebas reales, tomó las medidas y decidió qué versiones usar. Las reglas de 2026 no mencionan la IA; estamos confirmando con WRO Puerto Rico cómo aplican las reglas 3.3 y 3.7.

## Related documents

[Submission status](WRO-Documentation.md) · [Document index](README.md) · [Project home](../README.md)
