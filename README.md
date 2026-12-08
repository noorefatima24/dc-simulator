# DC Circuit Lab

A dependency-free, single-page DC circuit editor and modified nodal analysis solver. Open `index.html` directly in a modern browser.

## Code structure

- **HTML** provides the circuit board, component controls, ground selector, and results area.
- **CSS** styles the dotted grid, responsive layout, component editor, and results.
- **JavaScript** keeps the circuit model, draws its branches as SVG, and solves it with modified nodal analysis (MNA). Resistors stamp conductance into the nodal matrix; ideal voltage sources and wires add branch-current unknowns. A pivoted Gaussian elimination solves the resulting linear system.

The starter circuit is a 5 V DC source in series with two 1 kΩ resistors. Its midpoint is 2.5 V, and the series current is 2.5 mA.

## Use

1. Select a source, resistor, or ideal wire, then click two points on the grid to place its endpoints. Clicking an existing node connects to it; clicking elsewhere creates a node. Use **Cancel** or **Escape** to exit placement mode.
2. Drag a component to reposition it, or drag a node to move its connected branches. The electrical connections stay attached to their nodes.
3. Set each branch's **From** and **To** nodes. A wire is a zero-volt connection between its endpoints.
4. Set source voltages and positive resistor values, and choose the ground reference node.
5. Select **Run analysis** to see every connected node voltage and branch current. Positive current follows the branch's From-to-To direction.

The solver reports an error for circuits without a unique solution, such as floating nodes or conflicting ideal voltage sources.