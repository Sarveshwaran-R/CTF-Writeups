# ORIKES

**Category:** Reverse Engineering  
**Author:** Scarly  

## Challenge

You get `ORIKES.zip`, a Linux x86-64 boss-fight game built with raylib (a stripped `bossfight` binary, its assets and the shared libraries it needs).

```bash
cd ORIKES
LD_LIBRARY_PATH=./lib ./bossfight
```

The dialogue is full of *Sekiro* references.

## Solution

### 1. Nothing in the game prints the flag

You can play and beat the boss, but no flag appears. The binary does contain AES-128 code and a routine that checks for an `aes` marker, decrypts and strips PKCS#7 padding, but the game never calls it. The job is to rebuild the key and find the ciphertext yourself.

### 2. The boss's attacks are the key

The boss has four attacks, which correspond to 2-bit values:

| Attack | Value |
|---|---|
| THRUST | 0 |
| SLASH | 1 |
| JUMP | 2 |
| SWEEP | 3 |

In the middle of the fight there is a SPECIAL phase where the boss performs exactly 16 attacks. They aren't stored anywhere in the binary. Each one is generated on the fly by a **xorshift32** PRNG, which is easy to spot because of its shifts of 13, 17 and 5:

```c
x ^= x << 13;
x ^= x >> 17;
x ^= x << 5;
attack = x & 3;
```

When the SPECIAL phase starts, the generator is seeded with the constant `0x75BBE303`. The other phases use different seeds, so only this one matters.

Running the generator 16 times gives:

```
JUMP SLASH THRUST SLASH SWEEP THRUST SWEEP JUMP SWEEP THRUST JUMP SWEEP JUMP SWEEP SLASH THRUST
 2    1      0      1     3      0      3     2     3      0     2     3    2     3     1     0
```

### 3. Pack the attacks into a number

`pack16` puts the 16 two-bit values into one 32-bit integer, first attack in the top bits:

```
10 01 00 01 | 11 00 11 10 | 11 00 10 11 | 10 11 01 00  =  0x91CECBB4
```

### 4. Turn the number into a key

The packed value goes through `kmix`, which builds four 32-bit words (`rol32` is a 32-bit rotate left):

```python
a = s ^ 0x6D3A91C5
b = (rol32(s, 7) + 0x13579BDF) & 0xFFFFFFFF
c = rol32(s ^ b, 13) ^ 0xA5C31E27
d = ((a + c) & 0xFFFFFFFF) ^ rol32(b, 17)
```

Written out as little-endian bytes, `a || b || c || d` is the AES-128 key:

```
715af4fc2776bdfa497371d2c0382a23
```

### 5. Find the real ciphertext

The binary contains several blobs that start with the bytes `61 65 73` (`aes`). Most are decoys that nothing points to. The real one is a four-node linked list, where each node is `{ data*, length, next* }`. You find it by following the references from the decryption routine, or by looking for the node that points at a blob starting with `aes`.

In the shipped build the chain is (file offsets):

```
0x77a0 -> 0x7770 -> 0x7740 -> 0x7720
```

Concatenated, that is 51 bytes: the 3-byte `aes` marker followed by 48 bytes (3 AES blocks) of ciphertext.

### 6. Decrypt

Decrypt the 48 bytes with AES-128-ECB using the key from step 4, then remove the PKCS#7 padding.

## Flag

`L3m0n{44b23d1aa03f4d10db66b82e0f683761}`
