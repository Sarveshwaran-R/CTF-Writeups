# Steal a Brainrot

**Category:** Misc  
**Author:** Scarly  

## Challenge

A single file, `chall.mp4`: a ranking video of 20 brainrot animals.

## Solution

### 1. Notice the odd cuts

Between the animals there are very short cuts that don't belong to the ranking. They show static-looking black and white dots, and a small line of text: *"Written in Ghost Font"*.

### 2. What Ghost Font is

[Ghost Font](https://www.mixfont.com/ghost-font) is an experimental typeface by Mixfont. The letters are made of dots that look exactly like the background, so **a single frame shows nothing**. The text only becomes readable when the frames are played one after another, because the dots inside the letters move differently from the ones around them. The "Written in Ghost Font" caption is a decoy that the tool adds on purpose.

So the cuts in the video are the frames of one Ghost Font animation, scattered through the ranking. We need to pull them out, put them back in order and play them.

### 3. Extract the frames

Dump the video to images and pick out the 20 dot frames, one per animal:

```bash
ffmpeg -i chall.mp4 frames/%05d.png
```

You can also scrub through the video and screenshot them by hand.

### 4. Put them in order

The order is not the order they appear in the video. Each hidden frame belongs to the animal it follows, and **the animal's rank in the list gives the frame's position** (rank 1 is the first frame, rank 20 is the last). Rename the files `frame_01.png` to `frame_20.png` by rank.

### 5. Rebuild the animation

```bash
ffmpeg -framerate 24 -i "frame_%02d.png" -c:v libx264 -pix_fmt yuv420p reconstructed.mp4
```

The exact frame rate isn't important as long as the frames play smoothly. The clip is under a second long, so loop it in your player. The text now appears as the dots move:

```
fd88e5ae41acaa44
```

## Flag

`L3m0n{fd88e5ae41acaa44}`
