# Ronay Turap Üneşi

Computer engineering student interested in gameplay programming, vehicle dynamics and software reliability.

[DriveCore](#drivecore) · [RONAI](#ronai) · [FindFast](#findfast) · [Print Queue Simulation](#print-queue-simulation)

## DriveCore

**Driving simulation in development** · C++ · Unreal Engine 5 · Chaos Physics

![DriveCore prototype showing the sedan on the Unreal Engine test track](drivecore-sedan.jpg)

**Could you recognize your car by feel?** In the city I’m designing, inspired by Istanbul, two cars of the same model can develop distinct handling as their owners decide what to repair and upgrade. A steep shortcut might make sense in one car and send you looking for the coastal route in the other.

### Inside the prototype

I use AI-assisted development to explore vehicle dynamics and gameplay systems. My work focuses on how the car responds to the player, how the camera communicates that response and how to verify that changes behave as intended.

- **Handling.** I tuned steering and camera motion together so the player can feel weight transfer under braking and still make small corrections with a keyboard.
- **Vehicle identity.** Cars share a model definition, while each vehicle keeps its own parts and history. This lets two identical sedans evolve independently.
- **Impact detection.** The prototype maps a contact point and direction to one of 62 regions on the sedan and identifies neighboring parts. This is the foundation for a future damage and repair system.

| Modular assembly | Impact regions |
| --- | --- |
| ![Sedan with the hood, trunk and side panels open](drivecore-assembly.jpg) | ![Diagnostic view showing the sedan’s color-coded impact regions](drivecore-regions.jpg) |

### Keeping the visuals and physics in sync

On uneven ground, a visible gap appeared between the tires and the road. I reduced that gap from 2.1 cm to 0.24 cm and checked the physics output across 13 vehicles. The results matched the original runs, confirming that the visual correction preserved the handling.

## RONAI

**Personal productivity assistant for Windows** · TypeScript · React · Tauri · Rust · SQLite

I developed RONAI to bring tasks, habits and reminders into one daily routine. An integrated AI assistant can act on the user’s behalf, and the user can review and undo its actions.

- A single set of rules coordinates in-app reminders and Windows notifications to prevent duplicates.
- Before a database migration, the app verifies the integrity and schema of a backup. If either check fails, the migration stops.

## FindFast

**Memory-efficient word lookup** · C++ · Team of three

My teammates and I built a hash table for word searches. We encoded short words as 64-bit keys and allocated nodes in blocks of 32 to reduce memory overhead. I also checked the project’s time complexity analysis against the implementation.

## Print Queue Simulation

**Concurrent systems** · Java · Semaphores

I modeled multiple clients submitting jobs to a bounded queue while several printers process them concurrently. Semaphores coordinate access to the queue.

All 315 tests passed. Across 76,180 print jobs, every job was processed exactly once.

---

### Asset credit

The DriveCore screenshots feature a modified version of [Kiri ’86 – Low poly model](https://sketchfab.com/3d-models/kiri-86-low-poly-model-5c17c582ef9549798f694b660feea42a) by Daniel Zhabotinsky, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include separating components, adapting proportions and wheel geometry, replacing materials and removing badges.
