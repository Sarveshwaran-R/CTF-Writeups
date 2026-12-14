# Watch Dogs

**Category:** OSINT  
**Author:** Scarly  
**Flag format:** `L3m0n{Cafe_Name}` (spaces become underscores)

## Challenge

A fake internal memo from Blume Corporate Security: the CEO is suspected of leaking `ctOS` schematics to a broker during his morning run in Chicago. All we get is the raw telemetry from his watch, `morning_run.gpx`, and we have to name the café where the handoff happened.

The last line of the description, *"He lies he hadn't Bean there"*, tells you it's a coffee place.

## Solution

### 1. Look for what's different in the GPX

The file has 1,685 trackpoints. Each one has a position, a timestamp, heart rate (`hr`) and cadence (`cad`). For almost the whole run cadence sits around 160, but 42 points have `cad = 0`:

```bash
grep -c '<gpxtpx:cad>0</gpxtpx:cad>' morning_run.gpx
# 42
```

### 2. Find the four stops

The 42 points are not scattered. They form four pauses of 27 to 36 seconds, each at a different corner of the route. Those same points are also the only ones with a `<gpxtpx:course>` tag, which is a compass bearing a watch would not normally log while standing still.

| Stop | Area | Duration | Position | Bearing |
|---|---|---|---|---|
| P1 | River North | 30 s | 41.890200, -87.630400 | 216.6° |
| P2 | Fulton Market | 36 s | 41.888600, -87.652400 | 133.2° |
| P3 | Near West | 27 s | 41.872400, -87.648200 | 36.6° |
| P4 | South Loop | 33 s | 41.873060, -87.630200 | 313.3° |

### 3. Find where the lines cross

All four bearings point inward at the same place. You don't even need the bearings: draw a line from P1 to P3 and another from P2 to P4 (opposite corners) and they cross at

```
41.880200, -87.640400
```

### 4. Look up the coordinates

Paste the coordinates into Google Maps or OpenStreetMap. They land on **The Foyer Café**, 525 W Monroe St, Chicago, in the West Loop. It's a small café inside an office building, so you can't just guess a popular one.

Keep the accent in the name when you build the flag.

## Flag

`L3m0n{The_Foyer_Café}`
