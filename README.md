# FoldIt

FoldIt invents a new paper plane each time and shows you, fold by fold, how to make it from one A4 sheet.

**[Open FoldIt](https://lareiter.github.io/FoldIt/)**

## How to use it

You need a sheet of A4 paper and a ruler, because nearly every plane has a few measured folds.

1. **Pick a type.** Choose Bionic (birds, bats and gliding seeds) or Classic (darts and gliders).
2. **Meet your plane.** The finished plane turns slowly so you can see every side. Press **New plane** if you want a different one.
3. **Fold along.** Press the arrow to start. Each step shows one fold as a repeating animation seen from above, with a short instruction. The left and right arrow keys also work.
4. **Save it if you like it.** On the last screen, press **Save design** and then **Yes**. Saved designs appear on the start screen, where you can fold them again or delete them.

Classic guides have about 11 steps and Bionic guides about 15. If you leave in the middle of a guide, the page reopens at the same step for up to 12 hours.

## Good to know

- **The flight check is an estimate.** Every plane passes a calculation of balance, wing size and stability, assuming 80 g paper. When this was written, no invented plane had been recorded as folded and thrown for real.
- **Bionic planes are less certain.** About half pass only narrowly. If one flies badly, try bending the back edge of the wings up a little.
- **Some folds are thick.** A fold can go through up to 8 layers, so press firmly.
- **Your designs stay in your browser.** Nothing is uploaded. Saved designs do not follow you to another browser or device, and clearing the browser's site data deletes them.
- **Only tested in Chrome.** Safari and iPhone have not been tested.

## Run it locally

The whole app is one file. Download `index.html` and open it in your browser. There is nothing to install, and it works without an internet connection.

## How a plane is invented

The algorithm, called SeedFold, was made for this project:

1. A random number (the seed) picks a type of plane, such as a dart or a bat.
2. It folds virtual paper one step at a time and refuses folds that hands could not make.
3. The finished plane goes through the flight check. If it fails, the folds are adjusted and it is checked again.
4. Among the planes that pass, the one with the best mix of flight and looks is shown.

The same class (Bionic or Classic) and seed always give the same plane.

The full description is in [algorithm.md](algorithm.md).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete app: folding engine, flight check, animations and saved designs |
| `algorithm.md` | Full description of the SeedFold algorithm |

## Credits

The fonts [Rubik](https://fonts.google.com/specimen/Rubik) and [Caveat Brush](https://fonts.google.com/specimen/Caveat+Brush) are included in the page under the SIL Open Font License.
