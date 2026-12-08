# ERA · WRO Future Engineers 2026

**Student Engineers** from Vocacional Manuel Méndez Liciaga in San Sebastián, Puerto Rico

Autonomous vehicle built with LEGO SPIKE Prime

[Engineering journal in English (PDF)](Docs/ERA-Engineering-Journal-WRO-2026.pdf) · [Libreta en español (PDF)](Docs/ERA-Libreta-de-ingenieria-WRO-2026.pdf) · [Editable editions and archive](Docs/README.md) · [WRO submission status](Docs/WRO-Documentation.md) · [Use of AI](Docs/AI-Use.md)

<img src="Mechanics/Vehicle%20Photos/front.jpg" alt="ERA with its front distance sensor and front wheels visible" width="580" />

## December test

During the December 1–7 work period, we finished the practice version of the SPIKE Prime program for the Obstacle Challenge. In a practice run, ERA completed **two laps in three minutes**, as reported by the team. Page 7 of the engineering journal records the result and the remaining validation work.

The full international Obstacle Challenge calls for three laps, correct passage of the traffic signs and parallel parking in a three-minute round. For the next validation run, we need to match the test to the exact SPIKE project, vehicle build and track layout, then record lap times, passing sides, contacts and the stop. A continuous video can document the run from the start signal through parking.

## Team

| Member | Responsibility |
| --- | --- |
| Adrián Iván Jiménez González | Programming |
| Carlos Elvin Cabán Martínez | Information and documentation |
| Joniel Emanuel Torres Traverzo | Vehicle design |
| Javier González Hernández | Teacher and coach |

ERA is the name of our car. Its ultrasonic sensor looks like a pair of eyes, and the name marks a new stage in our robotics work. [Team and event photographs](General%20Photos/README.md)

## Mobility and mechanical design

We started with a compact four-wheel concept inspired by the layout of a Formula 1 car. We wanted to reach the motors and sensors easily during workshop adjustments. In April we used a three-wheel prototype for sensor and movement tests. The later photographs show a four-wheel chassis with separate drive and steering motors.

We changed the front sensor mount in April to improve readings from the mat. In September we considered adjusting the rear axle and gears to reduce load on the drive motor. We reinforced the chassis around the end of September and added front wheel supports in October to limit unwanted movement and vibration. These are the reasons for the changes recorded in the journal. The final gear ratio, build dimensions, mass and effect on lap time still need measurements.

[Six vehicle views](Mechanics/Vehicle%20Photos/README.md) · [Rear axle, steering and assembly photos](Mechanics/README.md)

## Power and sensors

The SPIKE Prime hub battery powers the controller and the wired LEGO components. The following port map comes from the published screenshots for versions #6, #7 and #8. The hardware used in the December practice still needs to be matched to the final project file.

| Port | Role in the published reference versions |
| --- | --- |
| A, E | Side clearance. Version #7 identifies A on the left and E on the right. |
| C | A distance event triggers a corner turn. Check the sensor’s mounting position on the vehicle. |
| D | Drive motor for forward travel and stopping. |
| F | Steering motor and steering position. |
| Hub IMU | Yaw reference to correct the heading. |

In April we adjusted and recalibrated the floor-facing color sensor. A scratched color sensor made readings less reliable in May. We obtained spare sensors in August and continued testing with different speeds and turn angles. For a reproducible calibration, record sensor heights and angles, mat and lighting conditions, measured readings, decision thresholds and battery state. Current draw and battery endurance remain to be measured.

[Electronics notes](Electronics/README.md) · [Wiring diagram](Electronics/Diagrams/hub-connections.svg)

## Software and challenge strategy

The documented SPIKE block programs initialize heading variables, center the steering and drive forward. Side distance readings guide clearance corrections. The distance event on C triggers a turn, and yaw helps the car settle on the next heading. The reference versions differ in the way they coordinate those actions.

| Version | Turn strategy |
| --- | --- |
| [#6](Code/SPIKE%20Prime/ACTU-04-September/Version-06/code-01.png) | Starts a turn from a distance event and resets yaw after the corner. |
| [#7](Code/SPIKE%20Prime/ACTU-04-September/Version-07/code-01.png) | Uses the Count variable to coordinate turning and forward travel, with 6- and 7-inch side clearances. |
| [#8](Code/SPIKE%20Prime/ACTU-04-September/Version-08/code-01.png) | Keeps a heading reference for successive 90-degree turns and handles angle sign changes. |

In the Open Challenge work, we adjusted the program for either driving direction and restored mat boundary detection in November. In the Obstacle Challenge work, we rebuilt the routines and tested passing a pillar according to its color before returning to the route. Lowering the speed gave the car more room to reposition. Under the base rules the car passes on the right of a red pillar and on the left of a green one. The optional international Surprise Rule uses a pillar of changed color and height, with the passing side determined by its original color. ERA’s performance on that variant remains to be validated.

The public screenshots describe the distance and yaw reference versions. The December color logic and the final startup behavior can be reviewed when the matching project is available. [Programming gallery](Code/README.md) · [Version inventory](Docs/software-versions.json)

## Reproducing a workshop test

1. Open the matching project in the [LEGO Education SPIKE app](https://education.lego.com/en-us/downloads/spike-app/software/). The team keeps the editable projects locally.
2. Compare the program’s motor and sensor ports to the actual build. With the car supported, check drive direction and steering center before testing on the track.
3. Download the project to the hub by USB. For an international round, verify the Slot 1 startup procedure in §9.11, including the wait for the start button.
4. Test both directions, vary starting and pillar positions, and record the program version, setup, battery, elapsed time, lap count, correct passes and parking result.

At the October 3 competition a USB drive carrying the newer programs failed. We recovered an older version and spent part of practice adjusting it. In November we added backup copies and built a digital track simulator to continue working during the school break. These changes helped us resume testing, while the physical track remained the place to verify the driving result.

## Use of artificial intelligence

We used an AI assistant, **Claude** by Anthropic through Claude Code, from late November to December 2026. The team designed and built ERA, wrote all of the Open Challenge programs and wrote the first version of the Obstacle Challenge program. The AI then improved and extended the Obstacle Challenge program a lot, based on our test reports from the real track. It also built testing tools (a robot and track emulator, a Bluetooth sensor logger and a random layout generator), analyzed our run logs and helped write the documentation. The team ran every real test, took the measurements and chose which versions to keep.

The 2026 rules do not mention AI by name. Rule 3.3 says coding of the vehicle may be done only by the team, and rule 3.7 says the control program must be the team's own work. We describe our AI use in full so judges can see exactly how the solution was made, and we are confirming with WRO Puerto Rico how these rules apply. [Full description of our AI use](Docs/AI-Use.md)

## WRO documentation and evidence

The [engineering journal](Docs/ERA-Engineering-Journal-WRO-2026.pdf) covers mobility, power and sensors, software and obstacles, engineering decisions, and reproducibility. The repository contains vehicle views, team photos, version screenshots, wiring and [five practice clips](video/video.md).

For a complete international submission, the remaining evidence includes the competition SPIKE project and documented code, one public or unlisted YouTube link per challenge with at least 30 seconds of autonomous driving, and confirmation of the final build and team photo. Submission dates and the commit evaluated by judges require confirmation. The rules of the local organizer apply to national and regional events in Puerto Rico.

[Submission status and official references](Docs/WRO-Documentation.md) · [Full document index](Docs/README.md) · [Guía en español](Docs/GUIA-ES.md)
