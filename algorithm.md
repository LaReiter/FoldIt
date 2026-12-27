# SeedFold: how FoldIt invents a paper plane

SeedFold turns a random number (the seed) and a class (Classic or Bionic) into a complete folding guide for one sheet
of A4 paper. It folds virtual paper one step at a time, checks that hands could make every fold, and estimates whether
the finished plane will glide.

## 1. Overview

1. The seed and the class pick a **family**. Classic has dart, lock glider and glider. Bionic has bird, bat and
   gliding seed.
2. A **fold grammar** for that family proposes folds one at a time. Each fold is placed by looking at the paper as it
   lies: this corner to that crease, this edge onto that edge, or a measured distance from an edge or corner.
3. Each fold is made on **virtual paper** that keeps track of every layer. A fold that a person could not make is
   refused at once.
4. The finished plane is opened in 3D and goes through a **flight check** of balance, wing area, speed, stability and
   symmetry.
5. If the plane fails, or passes only narrowly, a **trim loop** changes one measure at a time and folds it again. If
   that does not help, a new nose is grown from the same seed.
6. Among the candidates that pass, the one with the best mix of flight score and style score becomes the guide.

The same class and seed always give the same plane.

## 2. The virtual paper

### 2.1 Paper and coordinates

- The sheet is A4, 210 x 297 mm, 80 g/m2.
- All points are in millimetres, seen from straight above: x to the right, y up. The nose always points up.
- The line of symmetry is always x = 105.
- The paper is a stack of flat, convex faces, lowest layer first. A fold cuts the faces it crosses in two.

### 2.2 One fold

- Every fold is one straight fold towards the folder. The flap lifts, turns over the crease and lands on top of the
  stack. There are no mountain folds, tucks, squashes or reverse folds.
- If the paper must fold the other way, it is turned over first.
- A fold moves all layers, only the front half of the plane (for the wings), or only the layers from a given one
  upwards (for small flaps).
- Every fold ends flat. The one exception is the last step, which opens the wings.
- Some creases are folded and then opened again, so that only the mark is left.

### 2.3 Rules that keep every fold possible

| Rule | How it is enforced |
| --- | --- |
| Left and right match | Every fold lies on the centre line, runs level across it, or has a mirrored twin |
| One simple flap | The flap may stay joined to the resting paper only along the fold line. Otherwise the fold is refused |
| Nothing in the way | The flap is always the top of the stack on its side of the line |
| Not too thick | At most 8 layers at one crease |
| Big enough to hold | The crease is at least 20 mm long, and the flap at least 8 mm deep and 150 mm2. For wing tips the limits are 6 mm and 100 mm2. A wing is at least 50 cm2 |
| No slivers | A cut that leaves a piece under 4 mm2 or under 1.5 mm deep is refused |
| Corners stay on their side | A corner flap may not cross the centre crease |
| Easy to place | Every crease follows a corner, an edge, an earlier crease or a measured distance |
| Not too long | At most 22 steps |

### 2.4 The finished plane in 3D

The last step opens the wings, stands up the wing tips and stands the plane on its body, all at once. The folds are
taken in reverse order, and each flap is turned about its crease until it reaches its resting angle. Then the plane is
stood up and pitched so that the wing creases are level.

An angle of 180 degrees means folded flat, 90 means square to the paper beside it, and 0 means not folded.

| Crease | Resting angle |
| --- | --- |
| Wing | 75 to 85 degrees, so the wings rise 5 to 15 degrees from level |
| Wing tip | 90 degrees for Classic, 45 to 75 for Bionic, where the tips lean outwards |
| Crease across the wing | 30 or 40 degrees, which lifts the outer wing |

## 3. Inventing a plane

### 3.1 Random numbers

- The text `<class>:<seed>:seedfold<version>` is hashed with 32-bit FNV-1a to a number h.
- Attempt k uses the random number generator mulberry32, started at h + k x 0x9E3779B1.
- The first number drawn picks the family. The weights are dart 4, lock glider 3 and glider 3 for Classic, and bird 4,
  bat 3 and seed 3 for Bionic.

### 3.2 The fold moves

Each move finds its crease from the outline of the paper as it lies. In mirrored pairs, the left side is folded first.

| Move | What it does | Choice |
| --- | --- | --- |
| Centre | Fold in half lengthwise and unfold | none |
| Corner | Both top corners to the centre crease | Crease starts 0 to 40 mm from the centre |
| Edge | Both slanted front edges in to the centre crease | none |
| Nose down | Fold the nose down along a level line | Through or up to 40 mm below the side corners, to the point where the corners meet, or 15 to 30 mm from the tip |
| Lock | Fold a small triangle up over two corner flaps | none |
| Head | Fold the hanging tip back up so it sticks out past the top edge | Sticks out 25 to 45 mm |
| Ear | Corner to the centre crease, then its point back out past the front edge | Crease meets the centre 50 to 80 mm up from the flap's point |
| Band | Fold the top edge down, then roll it over along its own edge | 15 to 25 mm wide, 2 to 6 folds |
| Cut corner | Fold a tail corner up or a front corner back, measured along both edges | In steps of 10 mm |
| Body | Fold in half along the centre crease | Flaps inside or outside |
| Wing | Fold the top wing down, turn over, and match it on the other side | Level, tapered, or slanted edge onto the folded edge |
| Wing tip | Fold the wing tip back up | A strip or a taper |
| Bend | Fold the wing tip to the wing crease and unfold | none |

A move that does not fit the paper as it lies is refused. A fold that defines the family must succeed, or the attempt
is dropped. Other folds are skipped if they do not fit. Cut corners are made smaller in 10 mm steps until they fit.

### 3.3 Classic families

Classic planes have straight lines, a pointed or blunt nose, and wing tips that stand straight up. The back edge of
the sheet is never folded.

| Family | Folds before the body fold |
| --- | --- |
| Dart | Centre, corner, edge. Then edge again (20%), a blunted tip (30%) or nothing (50%) |
| Lock glider | Centre, corner, nose down, corner. Then the lock if a big enough triangle sticks out, otherwise sometimes edge |
| Glider | Centre, then one of three: a band and corners; corners, nose down to where they meet, and corners again; or blunt corners and edge |

### 3.4 Bionic families

Bionic planes borrow features from nature: heads, ears, tapered tails, swept wings and leaning wing tips.

| Family | Folds before the body fold | Looks like |
| --- | --- | --- |
| Bird | Centre, corner, nose down, head. Then often swept shoulders and a tapered tail | A head and beak in front, and a narrow tail |
| Bat | Centre, then corners and nose down, or a band. Then ears and a clipped tail | Two ears beside the nose, and a wide wing |
| Seed | The sheet is turned sideways first. Centre, a band of 4 to 6 folds, front corners swept back, and sometimes a tapered tail | A wide flying wing with a thick front edge, like the gliding seed of the Javan cucumber |

The seed family turns the sheet because a wing folded from an upright sheet can never be wider than 21 cm.

### 3.5 Body and wings

| | Classic | Bionic |
| --- | --- | --- |
| Flaps outside | 40% | 30% |
| Wing crease | Dart: edge onto edge 40%, level 30%, tapered 30%. Others: level 60%, tapered 40% | Bird: always tapered from the tip of the head. Others: level 60%, tapered 40% |
| Body depth | 15 to 35 mm | 15 to 30 mm, or 10 to 20 mm for seeds |
| Wing tips | None 40%, upright strip of 10 to 25 mm 60% | Leaning tip 50%, bend 30%, both 20% |

These are the starting values. The trim loop may change them.

### 3.6 Trim loop

A candidate is trimmed if it fails the flight check, has a balance margin under 8%, or scores under 72.

1. List every change of a single measure by one step, such as the body depth, the nose fold, the width of the band or
   the size of a tail corner. One step is 5 or 10 mm, or one fold more or less in the band.
2. Fold and check each of these planes. Those that cannot be folded are dropped.
3. Keep the best one if it is better than the current plane, and repeat up to 6 times.

While a plane fails, "better" means closer to passing. Once it passes, "better" means a higher flight score. Parts
that do not change are remembered, so a change to the wings does not fold the nose again.

### 3.7 Choosing the winner

Each attempt grows one nose and tries three sets of body and wings on it. The winner is the passing candidate with the
highest

    0.5 x flight score + style score

    style score = 3 x corners in the outline seen from above (at most 14 count)
                + 6 for wing tips + 4 for a lock + 4 for a bend + 4 for a folded tail
                - 3 for each layer above 6 in the thickest fold
                - 1 for each step above 15

The style score favours planes with a detailed outline and special features that are not too fiddly to fold.

If no candidate passes, the next attempt grows a new nose from the same seed. After 40 failed attempts, a fixed plane
that has already been checked is used instead. This has not been needed in any test.

### 3.8 A different plane each time

The outline of each plane is stored in 4 mm strips. The difference between two planes is 1 - (shared area / combined
area) of their outlines, so 0 means the same outline.

When **New plane** is pressed, the new outline must differ by at least 0.25 from each of the last three planes of that
class. If it does not, another seed is drawn. After 12 tries, the most different plane is used.

## 4. The flight check

The flight check is a calculated estimate. It does not prove that a plane flies.

### 4.1 What is calculated

- **Balance point.** The centre of mass of all layers in the opened plane. The sheet weighs 4.99 g.
- **Wing.** The plane is seen from above and cut into 1 mm strips across the span. The strips give the wing area S,
  the span b, the average chord (the depth of the wing from front to back) and the aspect ratio A = b2 / S.
- **Centre of lift.** Each strip carries its lift at a fraction 0.25 + 0.25 / (1 + 0.6 x A) behind its front edge.
  This is a quarter of the chord for long wings and moves towards half for short, deep ones.
- **Balance margin.** The distance from the centre of lift forward to the balance point, as a share of the average
  chord. It is positive when the balance point is in front.
- **Glide speed.** sqrt(2 x weight / (1.225 x S x 0.5)), which assumes a lift coefficient of 0.5.
- **Side area.** The area seen from the side, and how far its centre lies behind the balance point, as a share of the
  length.
- **Grip.** The depth of the body below the balance point, where the fingers hold it.
- **Symmetry.** Left and right are compared strip by strip.

### 4.2 Limits

A plane passes only if all of these hold.

| Check | Limit | Why |
| --- | --- | --- |
| Balance margin | 5% to 40% | Too little and the plane tumbles, too much and it dives |
| Wing area | At least 150 cm2 | Less cannot carry the sheet |
| Glide speed | At most 3.6 m/s | A gentle throw must be enough |
| Side area | Centre at most 10% of the length in front of the balance point | Otherwise the nose swings away from the wind |
| Grip | 10 to 60 mm | There must be something to hold, but a deep body takes paper from the wings |
| Wing rise | 3 to 20 degrees | It brings the plane upright again after a tilt |
| Symmetry | Left and right differ by less than 1 mm2, and the balance point is within 0.01 mm of the centre | A lopsided plane turns |
| Aspect ratio | 0.5 to 3.2 | Outside this range the estimate cannot be trusted |

### 4.3 Flight score

A plane that passes gets a score of up to 100.

| Part | Share | Best at |
| --- | --- | --- |
| Balance margin | 45% | 10 to 25% |
| Wing area | 25% | 230 cm2 or more |
| Side area | 15% | Centre at least 10% of the length behind the balance point |
| Grip | 15% | 15 to 30 mm |

### 4.4 Comparison with known planes

The formula for the centre of lift was fitted to six planes whose behaviour is known.

| Plane | Known behaviour | Balance margin | Result |
| --- | --- | --- | --- |
| Classic dart | Flies | 11.8% | Pass, score 83 |
| Dart with a level body 2.5 cm deep | Flies | 24.5% | Pass, score 84 |
| Lock glider (Nakamura) | Flies well | 18.6% | Pass, score 79 |
| Sheet folded in half, with wings | Tumbles | -6.0% | Fail: balance |
| One pair of corner folds only | Stalls | 3.5% | Fail: balance |
| Needle dart with three edge folds | Barely glides | 33.7% | Fail: wing area 104 cm2, speed 3.9 m/s |

## 5. Same seed, same plane

- Random numbers use whole-number arithmetic only.
- Folding uses only addition, subtraction, multiplication, division and square roots. The angles of the finished plane
  come from a fixed table of sines and cosines.
- The ends of each crease are rounded to 0.0001 mm, and the fold is then made again from the rounded numbers. A stored
  guide therefore folds exactly as it did when it was invented.
- The search never looks at the clock, so a slow device gives the same plane as a fast one.

## 6. The guide as data

A finished plane is stored as a recipe: a JSON object of about 5 to 8 KB.

| Field | Meaning |
| --- | --- |
| `format`, `algo` | `foldit-recipe` and the version of the algorithm |
| `class`, `seed` | What the plane was made from |
| `muse` | The family: `dart`, `lock`, `glider`, `bird`, `bat` or `seed` |
| `paper` | Sheet size, and whether it starts upright or sideways |
| `steps` | The folds in order. The last step opens the wings |
| `flight` | Score, calculated numbers and an explanation of the result |
| `style` | The style score |
| `look` | The outline used to compare planes |

Each fold step has these fields:

| Field | Meaning |
| --- | --- |
| `id`, `role` | Name of the crease, and its part: `centre`, `nose`, `lock`, `tail`, `body`, `wing`, `tip` or `bend` |
| `before` | Optional. `turn` turns the paper over first, and `rotate` turns it sideways |
| `p1`, `p2` | The two ends of the crease, as the paper lies just before the fold |
| `moving` | The side of the line from p1 to p2 that moves, `left` or `right` |
| `dir` | Always `valley`, a fold towards the folder |
| `layers` | `all`, `front`, or the number of the lowest layer that moves |
| `unfold` | Optional. The paper is creased and opened again |
| `grab`, `lands` | A point to hold on the flap, and where it lands |
| `landmark` | How the fold is placed, such as `corner-to-crease` or `measure` |
| `measure` | The distances to measure, if any, in whole millimetres |
| `twin` | The matching fold on the other side |
| `text` | The instruction, at most 70 characters |

The last step has `kind` set to `open` and lists the resting angle of each crease in `rest`.

## 7. Results

Measured on seeds 1 to 300 of each class. Every plane was also folded again from its stored recipe.

| | Classic | Bionic |
| --- | --- | --- |
| Seeds that gave a plane | 300 of 300 | 300 of 300 |
| Families | Dart 127, lock glider 89, glider 84 | Bat 115, seed 112, bird 73 |
| Different sets of instructions | 250 | 298 |
| Steps: fewest / median / most | 9 / 11 / 14 | 11 / 15 / 20 |
| Layers in the thickest fold: median / most | 6 / 8 | 7 / 8 |
| Flight score: lowest / median / highest | 47 / 85 / 98 | 51 / 75 / 95 |
| Balance margin: lowest / median / highest | 8% / 11% / 39% | 5% / 7.1% / 11.1% |
| New noses needed: median / most | 0 / 4 | 1 / 6 |
| Time to invent, on a desktop computer: median / longest | 0.02 s / 0.06 s | 0.15 s / 0.4 s |

Birds are rarer than their weight suggests because their noses fail more often, and each new attempt draws the family
again.

## 8. Limitations

- **Paper is treated as having no thickness.** Real folds creep a little in thick stacks. Eight layers of 80 g paper
  are stubborn to crease.
- **The centre of lift is approximate.** Expect an error of about 5% of the chord. Planes with a balance margin of 5 to
  7% are the least certain. In the results above that is none of the Classic planes, but about half of the Bionic ones
  and most of the seed family.
- **Fine adjustment is not predicted.** A real paper plane often needs its back edges bent up a little, and a decent
  throw.
- **The side area limit is the weakest check.** The classic dart itself has its side area slightly in front of the
  balance point, so the limit only removes clear outliers.
- **Stiffness is not calculated.** The limit on aspect ratio stands in for it.
- **Heavier paper flies faster.** The balance stays the same, but the glide speed grows with the square root of the
  weight.

## 9. Examples

Two planes exactly as the algorithm made them. The outline (`look`) and the written explanation of the flight check are
left out to keep them short.

### 9.1 Classic, seed 5: a lock glider in 11 steps

```json
{
  "format": "foldit-recipe",
  "algo": 1,
  "class": "classic",
  "seed": 5,
  "muse": "lock",
  "paper": {"w": 210, "h": 297, "start": "portrait"},
  "steps": [
    {"kind": "fold", "id": "centre1", "role": "centre", "p1": [105, 0], "p2": [105, 297], "moving": "left", "dir": "valley", "layers": "all", "unfold": true, "grab": [0, 0], "lands": [210, 0], "landmark": "edge-to-edge", "text": "Fold the paper in half, left edge onto right edge, then unfold."},
    {"kind": "fold", "id": "nose1", "role": "nose", "p1": [105, 297], "p2": [0, 192], "moving": "right", "dir": "valley", "layers": "all", "grab": [0, 297], "lands": [105, 192], "landmark": "corner-to-crease", "text": "Fold the top left corner down to the centre crease.", "twin": "nose2"},
    {"kind": "fold", "id": "nose2", "role": "nose", "p1": [105, 297], "p2": [210, 192], "moving": "left", "dir": "valley", "layers": "all", "grab": [210, 297], "lands": [105, 192], "landmark": "corner-to-crease", "twin": "nose1", "text": "Fold the top right corner down to the centre crease."},
    {"kind": "fold", "id": "nose3", "role": "nose", "p1": [0, 182], "p2": [210, 182], "moving": "left", "dir": "valley", "layers": "all", "grab": [105, 297], "lands": [105, 67], "landmark": "measure", "measure": [{"from": [0, 192], "to": [0, 182], "mm": 10, "what": "below the side corner"}], "text": "Fold the nose down, creasing 1 cm below the two side corners."},
    {"kind": "fold", "id": "nose4", "role": "nose", "p1": [105, 182], "p2": [0, 77], "moving": "right", "dir": "valley", "layers": "all", "grab": [0, 182], "lands": [105, 77], "landmark": "corner-to-crease", "text": "Fold the top left corner down to the centre crease.", "twin": "nose5"},
    {"kind": "fold", "id": "nose5", "role": "nose", "p1": [105, 182], "p2": [210, 77], "moving": "left", "dir": "valley", "layers": "all", "grab": [210, 182], "lands": [105, 77], "landmark": "corner-to-crease", "twin": "nose4", "text": "Fold the top right corner down to the centre crease."},
    {"kind": "fold", "id": "lock1", "role": "lock", "p1": [95, 77], "p2": [115, 77], "moving": "right", "dir": "valley", "layers": 2, "grab": [105, 67], "lands": [105, 87], "landmark": "along-edge", "text": "Fold the small triangle up over the two flaps to lock them."},
    {"kind": "fold", "id": "body1", "role": "body", "p1": [105, 0], "p2": [105, 182], "moving": "left", "dir": "valley", "layers": "all", "grab": [0, 0], "lands": [210, 0], "landmark": "on-crease", "text": "Fold the paper in half along the centre crease, left onto right."},
    {"kind": "fold", "id": "wing1", "role": "wing", "p1": [130, 0], "p2": [105, 182], "moving": "right", "dir": "valley", "layers": "front", "grab": [210, 77], "lands": [32.201, 52.5771], "landmark": "measure", "measure": [{"from": [105, 0], "to": [130, 0], "mm": 25, "what": "from the folded edge at the tail"}], "text": "Fold the top wing down, from the nose tip to 2.5 cm in at the tail.", "twin": "wing2"},
    {"kind": "fold", "id": "wing2", "role": "wing", "before": "turn", "p1": [80, 0], "p2": [105, 182], "moving": "left", "dir": "valley", "layers": "front", "grab": [0, 77], "lands": [177.799, 52.5771], "landmark": "match-twin", "twin": "wing1", "text": "Turn the plane over and fold the other wing down to match."},
    {"kind": "open", "id": "open", "role": "open", "rest": {"wing1": 80, "wing2": 80}, "text": "Open the wings out level, lifting the tips a little."}
  ],
  "flight": {"pass": true, "score": 88, "numbers": {"massG": 4.99, "balanceFromNoseMm": 88, "liftFromNoseMm": 102.5, "marginPct": 10.5, "wingAreaCm2": 223, "spanMm": 176, "lengthMm": 195, "aspect": 1.39, "loadingNm2": 2.19, "glideSpeedMs": 2.68, "vanePct": 1, "gripMm": 12.1, "dihedralDeg": 10, "asymmetryMm2": 0, "cgSideMm": 0}},
  "style": 19
}
```

### 9.2 Bionic, seed 7: a bird in 15 steps

```json
{
  "format": "foldit-recipe",
  "algo": 1,
  "class": "bionic",
  "seed": 7,
  "muse": "bird",
  "paper": {"w": 210, "h": 297, "start": "portrait"},
  "steps": [
    {"kind": "fold", "id": "centre1", "role": "centre", "p1": [105, 0], "p2": [105, 297], "moving": "left", "dir": "valley", "layers": "all", "unfold": true, "grab": [0, 0], "lands": [210, 0], "landmark": "edge-to-edge", "text": "Fold the paper in half, left edge onto right edge, then unfold."},
    {"kind": "fold", "id": "nose1", "role": "nose", "p1": [105, 297], "p2": [0, 192], "moving": "right", "dir": "valley", "layers": "all", "grab": [0, 297], "lands": [105, 192], "landmark": "corner-to-crease", "text": "Fold the top left corner down to the centre crease.", "twin": "nose2"},
    {"kind": "fold", "id": "nose2", "role": "nose", "p1": [105, 297], "p2": [210, 192], "moving": "left", "dir": "valley", "layers": "all", "grab": [210, 297], "lands": [105, 192], "landmark": "corner-to-crease", "twin": "nose1", "text": "Fold the top right corner down to the centre crease."},
    {"kind": "fold", "id": "nose3", "role": "nose", "p1": [0, 182], "p2": [210, 182], "moving": "left", "dir": "valley", "layers": "all", "grab": [105, 297], "lands": [105, 67], "landmark": "measure", "measure": [{"from": [0, 192], "to": [0, 182], "mm": 10, "what": "below the side corner"}], "text": "Fold the nose down, creasing 1 cm below the two side corners."},
    {"kind": "fold", "id": "nose4", "role": "nose", "p1": [32.5, 139.5], "p2": [177.5, 139.5], "moving": "right", "dir": "valley", "layers": 2, "grab": [105, 67], "lands": [105, 212], "landmark": "measure", "measure": [{"from": [105, 182], "to": [105, 212], "mm": 30, "what": "past the top edge"}], "text": "Fold the tip back up so it sticks out 3 cm past the top edge."},
    {"kind": "fold", "id": "nose5", "role": "nose", "p1": [70, 182], "p2": [0, 60.7564], "moving": "right", "dir": "valley", "layers": "all", "grab": [0, 182], "lands": [105, 121.3782], "landmark": "corner-to-crease", "measure": [{"from": [105, 182], "to": [70, 182], "mm": 35, "what": "from the centre crease along the top edge"}], "text": "Fold the top left corner to the centre crease, starting 3.5 cm out.", "twin": "nose6"},
    {"kind": "fold", "id": "nose6", "role": "nose", "p1": [140, 182], "p2": [210, 60.7564], "moving": "left", "dir": "valley", "layers": "all", "grab": [210, 182], "lands": [105, 121.3782], "landmark": "corner-to-crease", "measure": [{"from": [105, 182], "to": [140, 182], "mm": 35, "what": "from the centre crease along the top edge"}], "twin": "nose5", "text": "Fold the top right corner to the centre crease, starting 3.5 cm out."},
    {"kind": "fold", "id": "tail1", "role": "tail", "p1": [60, 0], "p2": [0, 40], "moving": "left", "dir": "valley", "layers": "all", "grab": [0, 0], "lands": [36.9231, 55.3846], "landmark": "measure", "measure": [{"from": [0, 0], "to": [60, 0], "mm": 60, "what": "along the bottom edge"}, {"from": [0, 0], "to": [0, 40], "mm": 40, "what": "up the side edge"}], "text": "Fold the bottom left corner up, from 6 cm along to 4 cm up.", "twin": "tail2"},
    {"kind": "fold", "id": "tail2", "role": "tail", "p1": [150, 0], "p2": [210, 40], "moving": "right", "dir": "valley", "layers": "all", "grab": [210, 0], "lands": [173.0769, 55.3846], "landmark": "measure", "measure": [{"from": [210, 0], "to": [150, 0], "mm": 60, "what": "along the bottom edge"}, {"from": [210, 0], "to": [210, 40], "mm": 40, "what": "up the side edge"}], "twin": "tail1", "text": "Fold the bottom right corner up, from 6 cm along to 4 cm up."},
    {"kind": "fold", "id": "body1", "role": "body", "p1": [105, 0], "p2": [105, 212], "moving": "left", "dir": "valley", "layers": "all", "grab": [0, 60.7564], "lands": [210, 60.7564], "landmark": "on-crease", "text": "Fold the paper in half along the centre crease, left onto right."},
    {"kind": "fold", "id": "wing1", "role": "wing", "p1": [130, 0], "p2": [115.7614, 201.2386], "moving": "right", "dir": "valley", "layers": "front", "grab": [210, 60.7564], "lands": [42.2422, 48.8867], "landmark": "measure", "measure": [{"from": [105, 0], "to": [130, 0], "mm": 25, "what": "from the folded edge at the tail"}, {"from": [105, 212], "to": [115.7614, 201.2386], "mm": 15, "what": "from the nose tip along the front edge"}], "text": "Fold the top wing down: 1.5 cm in at the nose, 2.5 cm at the tail.", "twin": "wing2"},
    {"kind": "fold", "id": "tip1", "role": "tip", "p1": [63.7475, 19.4355], "p2": [57.3457, 86.4471], "moving": "left", "dir": "valley", "layers": 19, "grab": [42.2422, 48.8867], "lands": [79.2876, 52.4258], "landmark": "measure", "text": "Fold the wing tip up: 2.1 cm in at the back, 4 cm at the front.", "measure": [{"from": [45.1648, 28.3371], "to": [63.7475, 19.4355], "mm": 21, "what": "along the back edge, from the wing-tip corner"}, {"from": [42.2422, 48.8867], "to": [57.3457, 86.4472], "mm": 40, "what": "along the front edge, from the wing-tip corner"}], "twin": "tip2"},
    {"kind": "fold", "id": "wing2", "role": "wing", "before": "turn", "p1": [80, 0], "p2": [94.2386, 201.2386], "moving": "left", "dir": "valley", "layers": "front", "grab": [0, 60.7564], "lands": [167.7578, 48.8867], "landmark": "match-twin", "twin": "wing1", "text": "Turn the plane over and fold the other wing down to match."},
    {"kind": "fold", "id": "tip2", "role": "tip", "p1": [146.2525, 19.4355], "p2": [152.6543, 86.4472], "moving": "right", "dir": "valley", "layers": 30, "grab": [167.7578, 48.8867], "lands": [130.7124, 52.4258], "landmark": "match-twin", "twin": "tip1", "text": "Fold this wing tip back up to match the other one."},
    {"kind": "open", "id": "open", "role": "open", "rest": {"wing1": 85, "tip1": 75, "wing2": 85, "tip2": 75}, "text": "Open the wings out level and let the wing tips lean outwards."}
  ],
  "flight": {"pass": true, "score": 83, "numbers": {"massG": 4.99, "balanceFromNoseMm": 100.3, "liftFromNoseMm": 114.6, "marginPct": 9.1, "wingAreaCm2": 195.1, "spanMm": 136, "lengthMm": 215, "aspect": 0.95, "loadingNm2": 2.51, "glideSpeedMs": 2.86, "vanePct": 0.8, "gripMm": 17.1, "dihedralDeg": 5, "asymmetryMm2": 0, "cgSideMm": 0}},
  "style": 49
}
```
