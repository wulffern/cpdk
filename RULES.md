# Rules for analog blocks

They do not depend on the technology. Numbers and checks for one technology belong
in its guide, `tech/guide/`.

Each one is described with

- **Problem:** what goes wrong without it
- **Solution:** what to do
- **Comments:** cost, limitations and how to check it

| About | Rules |
|:--|:--|
| Power | Power up signal, high impedance nodes, start-up |
| Matching | Area, pairs, current mirrors |
| Gates and switches | A drain on the lowest metal, switches in the middle of the supply |
| Layout | Two cuts, supplies on the guard rings, capacitors as shields, one row height, area of the chip, sizes |

# Power

## Power up signal

**Problem:** A block that is not in use draws current

**Solution:** Give every analog block a pin that turns it off

The pin is called `PWRUP_<supply>`, for example `PWRUP_1V8`, and is high when the
block is on. The inverse, `PWRUP_N_1V8`, is made once at the top of the IP.

**Comments:** The current that is left is leakage

Look at it with the fastest transistors at the highest temperature. In that
corner the logic can leak more than the analog.

## High impedance nodes

**Problem:** A node that nothing holds can have any voltage in power down

It is set by leakage, and changes with temperature and with time. A gate on such a
node can turn on a transistor in a block that is off. The block then starts from
a state that no simulation has shown.

**Solution:** Hold every high impedance node with a transistor on the power up signal

Pull the gates of pmos to the supply, and the gates of nmos and the inputs of
amplifiers to ground. The voltage across the circuit is then zero, and it starts
from the same state every time.

**Comments:** One small transistor for each node, that leaks when the block is on

Nodes that are joined to a held node through a transistor that is on, or a
resistor, need none of their own. Use the place of a fill transistor.

To check it, find the operating point with the block off, at the highest
temperature. Every node shall be at a supply, or have a low resistance to one.
A voltage in between is a node that floats.

## Start-up

**Problem:** A start-up branch that is always connected draws current in power down

**Solution:** Take its supply after the transistor that turns the block off

**Comments:** Simulate power up from the off state, in the slowest corner at the lowest supply and temperature

A simulation where the supply and the power up signal rise together does not show
what happens after a long time in power down.

# Matching

## Area

**Problem:** Two equal transistors do not have the same threshold voltage

**Solution:** Choose the gate area in the schematic, from a simulation of the mismatch

The standard deviation is inversely proportional to the square root of the area.
Find out which transistor gives the most, and make that one larger.

**Comments:** Half the offset costs four times the area

The transistor that gives the most is often a small one: the single output of a
mirror with four diodes gives more than the four together. Low threshold
transistors can need several times the area for the same mismatch.

In small technologies the transistors are close, and the area matters more than a
common centre of the two.

## Pairs

**Problem:** The metal, the wells and the neighbours are not the same for both transistors in a pair

They give mechanical stress and change the doping, and that gives an offset that
is the same on every chip.

**Solution:** Place the two beside each other, and make one side the mirror image of the other

The mirror image has the wires in it, and what stands beside the pair. The
current runs in the same direction in both, since the cells are turned over about
an axis along the current. `DiffPair` in cicpy does this, and logs the metal
that has no mirror image.

**Comments:** A shift between two masks across that axis is not the same for both

With the same orientation it would be, but then the neighbours can not be the same
for both. The proof is in `tests/lean` in cicpy.

## Current mirrors

**Problem:** The transistors in a mirror do not have the same surroundings

**Solution:** Stack the diodes and the outputs in one column, with the same orientation

The gate is then one straight wire. `Mirror` in cicpy does this.

**Comments:** The number of transistors is any number, and the rest of the column is filled

Put other transistors of the same type in the free places first, and fill
transistors in what is left.

# Gates and switches

## A drain on the lowest metal

**Problem:** A gate is charged while the metals are etched, and gets traps in the oxide

The traps move the threshold voltage and give more flicker noise. An antenna check
does not find it, since that is about how much a gate can take.

**Solution:** Join the gate to a drain on the lowest metal

The junction of the drain takes the charge from the first metal on. In a mirror
the diode does it. A differential pair needs a transistor of its own that is
always off, in the same column, with its drain on the gate.

**Comments:** Only for gates that matter: differential pairs and current mirrors

The junction leaks at high temperature. Give both sides of a pair the same one.

## Switches in the middle of the supply

**Problem:** A transmission gate does not conduct when the node is half way between the supplies

At the lowest supply and temperature, the voltage from gate to source is below the
threshold voltage for the nmos and for the pmos.

**Solution:** Use one low threshold nmos

**Comments:** It leaks more, so check the highest temperature too

Several switches in series make it worse, since it is the conduction that is
missing. A node close to the supply needs a pmos.

# Layout

## Two cuts

**Problem:** One contact or via with a high resistance breaks the circuit

**Solution:** Have at least two cuts in every contact and via

**Comments:** Contacts on poly too

Leave room for them when the wires are placed. The via is wider than the wire, and
decides how close two wires can be.

## Supplies on the guard rings

**Problem:** Supply rails around a block take area, and the lowest metal has a high resistance

**Solution:** Lay a bar on a higher metal over the guard rings

The bar has the outline of the ring, so that two blocks can share it.
`addGuardBar` in cicpy does this.

**Comments:** The bar takes a track over the rings from the signals

## Capacitors as shields

**Problem:** Wires below a capacitor couple to its lower plate

**Solution:** Put the lower plate on a supply, and the signal on the upper plate

The space below can then have wires, tap cells and logic in it.

**Comments:** Not possible for a capacitor between two signals

Below a capacitor that sets a time or a voltage, only have logic that switches with
the block itself.

## One row height

**Problem:** Blocks of different height leave space between them

**Solution:** Choose one number of transistors on top of each other for the IP

The blocks are rows of the same height. They start and end on a guard ring, so that
the next one continues on it.

**Comments:** The number is different from chip to chip

Tall columns need less area for taps, and more fill in small blocks. Choose it from
the whole chip.

## Area of the chip

**Problem:** A small block with the least area does not give the smallest chip

What it leaves beside it can not be used.

**Solution:** Count the area of all the blocks side by side, with what is left between them

**Comments:** Few large blocks are better than many small ones

A block with columns of its own loses up to one column for each type of transistor.

## Sizes

**Problem:** A layout with other transistors than the schematic has not been simulated

**Solution:** Keep the number and the size of the transistors in the schematic, fill transistors too

The layout takes them as they are, and has the surroundings and the wires as its
task. It is made from the schematic, and no script has a distance in it that is not
from the rules of the technology.

**Comments:** Draw the layout before the long simulations

The parasitics change the result, and the corners must be run again anyway.
