# DC Circuit Lab

A dependency-free, interactive DC circuit editor and modified nodal analysis (MNA) solver. Open `index.html` in any modern browser; no build step or server is required.

## Features

- Interactive, snap-to-grid circuit board with movable nodes and components
- DC voltage sources, current sources, resistors, ideal wires, and ammeters
- Free placement of components and wires between existing nodes or new grid points
- Component movement, 90-degree rotation, deletion, undo, and clear-all controls
- Ground-reference selection and node renaming
- Interactive voltmeter probes for measuring the voltage difference between two nodes
- Modified nodal analysis for node voltages and branch currents
- Ammeter readings, component labels, From-to-To current direction, and wire currents
- Zoom in, zoom out, and fit controls
- Clear validation for missing grounds, floating nodes, shorted voltage sources, and incompatible ideal-source connections
- “Check My Answer” mode for comparing entered node-voltage and branch-current answers with the solver
- Responsive desktop and mobile layout

## Starter circuit

The page starts with a 5 V DC source, two 1 kΩ resistors, and an ideal wire forming a series circuit. Node N1 is at 5 V, N2 is at 2.5 V, and node 0 is the 0 V ground. The series current is 2.5 mA.

## How to use

1. Use **DC source**, **Current source**, **Resistor**, or **Ammeter** to choose a component type.
2. Select **Add Component**, then click two nodes or empty grid points. Existing nodes are reused automatically.
3. Select **Wire** and click two points to create an ideal 0 Ω connection. Wires share and update electrical node connectivity.
4. Use **Move/Select** to drag components and nodes. Dragging a component or node updates its connected branches.
5. Use **Ground** to select the 0 V reference node, or choose it from the **Ground reference** dropdown.
6. Use **Rotate** to turn a selected component 90 degrees, or use the rotate button in the Components panel.
7. Use **Voltmeter** to select two nodes and display first-node-minus-second-node voltage.
8. Edit source, resistor, and current values in the **Components** panel.
9. Select **Run analysis** to calculate node voltages and branch currents. Ammeter readings and voltmeter readings update from the solved circuit.
10. Select **Check My Answer** to enter and compare calculated voltages and currents with the simulator results.

Additional controls include Delete, Undo (Ctrl/Cmd+Z), Cancel/Escape, Clear All, node renaming, zoom, and fit.

## Solver behavior

The JavaScript solver builds the circuit using actual node connections, not only the drawing positions. Resistors contribute conductance stamps, while voltage sources, ammeters, and ideal wires add branch-current unknowns to the modified nodal analysis matrix. Positive branch current follows the branch's From-to-To direction.

The solver prevents reporting a result when the circuit is missing a ground, contains floating nodes, has a shorted voltage source or ammeter, or has no unique solution. Remove the invalid connection or add the required component and ground reference, then run the analysis again.

## Code structure

- **HTML** provides the board, toolbar, component editor, meter controls, ground selector, and results panel.
- **CSS** provides the dark responsive interface, snapped grid, component symbols, tool states, and result styles.
- **JavaScript** maintains nodes and branches, handles selection and dragging, routes wires and component paths, relabels connected nodes, performs MNA, and validates measurements and answer checks.

All application code is contained in `index.html`; `README.md` documents the project.
