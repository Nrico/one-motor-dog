# Build the one-motor dog

It clicks together, with no screws and no soldering. You need tweezers for the small plugs, and a dot of craft glue or super glue for the visor. The shopping list is in the [README](README.md#what-you-need).

This hasn't been printed yet. Have someone qualified check the design and wiring before you rely on it.

## Print

1. Print `print/1-test-pieces.3mf` first: one leg, one axle and two clips. Check that the knee comes free and the clips hold.
2. Then print `print/2-robot-dog.3mf`, which has everything.

Use PLA or PETG, about 101 g in all. Print at full size and leave every part lying the way it is. Turn supports off, above all in the knees: each leg prints with its knee already joined.

<img src="images/parts.png" width="760" alt="The printed parts and how many of each: torso, deck, two cranks, two one-dot legs, two two-dot legs, two long axles, two short axles, four clips, shell, head and visor">

## Put it together

The part you're adding is in color. Parts already in place are pale. Left and right are the dog's own.

### 1. Free each knee

<img src="images/step-01.png" width="620" alt="Free each knee">

- Hold the shin and wiggle the thigh until the knee gives.
- Keep working it until it swings freely.
- Sort the legs by the dots on their thighs: the two inner legs have one dot, the two outer legs have two.

### 2. Drop the contacts into the torso

<img src="images/step-02.png" width="620" alt="Drop the contacts into the torso">

- Leave the batteries out for now.
- The wired pair goes in the slot by the motor end, tabs up: the spring by –, the flat plate by +.
- The loose plate goes in the slot at the tail: its spring by –, its bump by +.

### 3. Lower the motor into its cradle

<img src="images/step-03.png" width="620" alt="Lower the motor into its cradle">

- Plug its red and black cable in first.
- The plug end points at the nose.

### 4. Click the power board onto its deck

<img src="images/step-04.png" width="620" alt="Click the power board onto its deck">

- Tuck the front end under the fixed lip.
- Press the back end down until the hook clicks.
- The IN socket goes at the hook end, nearer the batteries, and all sockets open to the dog's right side.

### 5. Plug in, then rest the deck in

<img src="images/step-05.png" width="620" alt="Plug in, then rest the deck in">

- Hold the deck just above the torso and bring the motor cable up through the long opening beside the board.
- Battery contacts: white plug into IN.
- Motor: into CH1.
- Button: one end of its cable into the button, the other into the socket marked SW0.
- Jumper plug: into SW1. The SW sockets are on the underside.
- Never put the button or a jumper in a CH socket. That can short the batteries.
- Rest the deck in place. Don't press it down yet.

### 6. Put in the batteries and test

<img src="images/step-06.png" width="620" alt="Put in the batteries and test">

- Match + and – to the marks on the floor.
- Hold the deck down lightly and slip one crank onto its shaft.
- Press the button. The top of the crank should move toward the tail.
- If it goes toward the nose, switch off, take the crank and deck off, and roll the motor half a turn about its long side. Leave the wires alone.
- Switch off before you go on.

### 7. Press the deck down

- Push both long edges until they click under the ridges.
- Check that no wire is caught under the deck or near the side holes.

### 8. Push a crank onto each shaft

<img src="images/step-08.png" width="620" alt="Push a crank onto each shaft">

- Turn the crank until its flat meets the flat on the shaft.
- Hold one crank while you push the other home.
- The two pins should point opposite ways.

### 9. Put an axle through each leg

<img src="images/step-09.png" width="620" alt="Put an axle through each leg">

- Do this on the table. Match the dots: the short axles and the inner legs have one, the long axles and the outer legs have two.
- Push the axle through the round end of the thigh, from the side away from the paw.
- Snap a clip into the groove at the axle's end. The leg should swing freely.

### 10. Drop the inner legs in

<img src="images/step-10.png" width="620" alt="Drop the inner legs in">

- These have one dot, like the notches they go in: front left and rear right.
- Press the block on the axle down into its notch, with the springy strips inside the wall. It should sit just below the rim.
- Then snap the leg's clip onto the crank pin, right against the crank.
- Paws point outward, and knees bend in toward each other.

### 11. Drop the outer legs in

<img src="images/step-11.png" width="620" alt="Drop the outer legs in">

- These have two dots, like the notches they go in: front right and rear left.
- Their clips sit on the same crank pins, outside the first pair.
- Pull on each leg: the axle blocks should not move, and every leg should still swing.

### 12. Give the dog its head

<img src="images/step-12.png" width="620" alt="Give the dog its head">

- The visor slips loosely into the slot in the face. Hold it there with a dot of glue.
- Press the head down onto the split peg on the neck. If it feels loose, add a dot of glue there too.

### 13. Click the button into the shell

<img src="images/step-13.png" width="620" alt="Click the button into the shell">

- Leave its cable plugged in.
- From below, slip one end of the button's board over the ledge nearer the head.
- Push the other end up until both side hooks click under the board.

### 14. Try it, then close the back

<img src="images/step-14.png" width="620" alt="Try it, then close the back">

- Hold the dog up and switch on for a moment. Nothing should rub, and the tops of both cranks should move toward the tail.
- Fold the button's cable flat over the batteries, away from the side holes.
- Press the shell down until the front and back tabs click.
- The shell also holds the four axles down.

### 15. Set it down and press the button

<img src="images/step-15.png" width="620" alt="Set it down and press the button">

- Start on a flat, hard floor.
- If a leg jams, switch off at once: a stalled motor gets hot.
- If the board's light goes out after a jam, press the button off and on.
- To change the batteries, lift the shell at the tail, then at the front, and push the cells out through the hole in the belly.

## If something isn't right

- **It walks backward.** Switch off, take out the deck and roll the motor half a turn about its long side. Leave the wires alone.
- **Nothing moves.** Check the batteries against the marks, the motor plug in CH1, and the jumper in SW1.
- **The board's light went out.** It shuts itself off when a leg jams. Clear the jam, then press the button off and on.
- **A leg drags or sticks.** Switch off and work that knee until it swings freely.
