# One-motor dog

<img src="images/walking.gif" width="720" alt="A white robot dog with teal legs and a teal visor trots across a pink floor">

A small robot dog that trots on one motor. Press the button on its back to start it, and press again to stop. There is no program, no soldering and no screws: the parts click together and the wires plug in.

**Nobody has printed it yet.** The animation shows the designed motion. Have someone qualified check the design and wiring before you rely on it.

**[Build it](BUILD.md)**: 15 steps with pictures, about 101 g of filament.

## What you need

These are Bambu Lab parts. Search their store for the code.

- LA009: N20 dual shaft worm gear motor, 3 V, with its cable
- IA005: power distribution board
- IA006: self-locking push button, with its cable
- IA008: AAA battery contact set
- 1 jumper plug for the power board
- 2 AAA batteries
- A dot of craft glue or super glue, for the visor

**Plug the button into SW0 and the jumper into SW1.** Never put either one in a CH socket. That can short the batteries.

## Print

| File | What's in it |
|---|---|
| [1-test-pieces.3mf](print/1-test-pieces.3mf) | One leg, one axle and two clips. Print this first to check the fit. |
| [2-robot-dog.3mf](print/2-robot-dog.3mf) | The whole dog |

The knees print already joined. Leave the parts lying as they are, and turn supports off. The dots show which leg goes where.

## How it trots

The motor has a shaft on each side, with a crank on each. The two cranks point opposite ways. Each one swings a front leg and a rear leg, so the dog steps with diagonal pairs, the way a real dog trots.

It walks straight ahead only, on flat, hard floors. If a leg jams, switch it off at once: a stalled motor gets hot.

## The design files

`design/` holds the source of every part as plain text: the sizes, shapes and how they fit together. The parts were designed with Claude in its 3D Builds tool, and the text is written for that tool. To print, you only need the files in `print/`.

## License

[MIT](LICENSE). Build it, change it, share it.
