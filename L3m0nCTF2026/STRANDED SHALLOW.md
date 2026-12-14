# Stranded Shallow

**Category:** Game Reverse Engineering  
**Author:** Scarly  


## Challenge

You wake up on a lonely island. There is a rumour of a tribe somewhere out here who can help you leave, and a warning not to fall through the map. You get a Windows Unity build of the game (`Stranded Shallow.exe` and its data folders).

## Solution

### 1. Talk to the NPC

Walk around the island until you find the NPC and press **E**. The dialogue is a block of gibberish:

```
a71479425470da03a876b855a2facad0da64b243dd629e7236725c97e7d11aac22a5b3fecd82c9d858f6ffe6367f127f22ffd379288f774a502ea4439d348b974e33d5180fe3c0c555e8258c5e780e58cfab
```

### 2. Decode the gibberish (it's a rabbit hole)

In CyberChef, apply these in order:

1. `Substitute` with plaintext `9f2a7c0e5b1d8364` and ciphertext `0123456789abcdef`
2. `From Hex`
3. `XOR` with the UTF-8 key `L3M0N`
4. `Zlib Inflate`

The output is:

```
CTF{nice_try_wrong_rabbit_hole}
TH1s_1s_Jus7_G1bb3rish
Dontbdumbtosubmitthis
```

It is a decoy and not the flag, and it has the wrong flag format anyway. The real solution is in the running game.

### 3. Attach Cheat Engine and find the NPC class

Start the game, attach Cheat Engine to it, and open **Mono → Mono Dissect**. Find the `NPCDialogue` class. It has two static fields we care about:

- `dialogueMode`
- `npcCoordinates`

### 4. Switch the dialogue mode

Change `dialogueMode` from `0` to `1`, go back to the game and talk to the NPC again. This time the NPC recites a poem:

> YOU LOOK UP FOR ANSWERS?  
> HA! SKY IS EMPTY.  
> YOU LOOK DOWN!  
> FREEDOM IS BURIED WHERE MY TOES REST.  
> YOU GO ONE, TWO? NO!  
> BUT GO A DOZEN MORE!

"Where my toes rest" means directly below the NPC. "One, two? No! A dozen more!" gives the depth: 2 plus a dozen is **14 units**.

### 5. Work out the target

Read `NPCDialogue.npcCoordinates` in Cheat Engine, which is the NPC's world position `(X, Y, Z)`. The hidden zone is at:

```
(X, Y - 14, Z)
```

### 6. Teleport there

In Mono Dissect open the `PlayerMovement` class and edit its static field `playerCoordinates`, setting it to the target from step 5. The player drops through the map into a hidden void under the island, which triggers the extraction sequence.

### 7. Read the flag

During extraction, sprite fragments of the flag fly together and assemble on screen. The game ships 96 real fragments (80×100 px, a 16×6 grid) mixed with 32 decoys, and the flag is handwritten:

![Assembled flag](assets/extraction-flag.png)

## Flag

`L3m0n{Wolli3!_LoS1en7o_Wolli3!}`
