Interactive Circuit Solver
Description

The Interactive Circuit Solver is a web-based educational tool designed to help electrical engineering students practice and understand fundamental circuit analysis techniques. This single-page application provides a hands-on approach to learning by allowing users to input their own component values into pre-defined circuit topologies and receive instant, step-by-step solutions.

This tool was created to provide a dynamic alternative to static textbook problems, enabling students to explore how changes in component values affect the overall behavior of a circuit.
Features

The solver currently supports five common methods for DC circuit analysis:

    Superposition Theorem: Analyze circuits with multiple sources by considering the effect of each source individually.

    Thevenin's Theorem: Simplify a complex circuit into an equivalent circuit consisting of a single voltage source and a series resistor.

    Norton's Theorem: Simplify a complex circuit into an equivalent circuit consisting of a single current source and a parallel resistor.

    Mesh Analysis: Solve for unknown loop currents using Kirchhoff's Voltage Law (KVL).

    Nodal Analysis: Solve for unknown node voltages using Kirchhoff's Current Law (KCL).

For each method, the tool provides:

    A clear SVG diagram of the circuit.

    Input fields for all component values (voltage sources, current sources, and resistors).

    A "Calculate" button to trigger the analysis.

    A detailed, step-by-step breakdown of the solution process, including the formulas used.

How to Use

Since this is a self-contained single-file application, getting started is extremely simple:

    Open the file: Download the circuit_solver.html file.

    Launch in a browser: Open the file in any modern web browser (like Chrome, Firefox, or Edge).

    Choose a method: Scroll to the analysis method you want to practice (e.g., "Mesh Analysis").

    Input values: Enter your desired values for the voltages and resistances in the corresponding input fields. The values on the circuit diagrams will update automatically as you type.

    Get the solution: Click the "Calculate" button for that section.

    Review the steps: A detailed solution will appear below the button, explaining the formulas and calculations used to arrive at the final answer.

Technologies Used

    HTML: For the structure and content of the web page.

    Tailwind CSS: For modern and responsive styling. All styling is done via CDN, so no local installation is required.

    JavaScript: For all the calculation logic, DOM manipulation, and user interaction.

Future Improvements

    AC Circuit Analysis: Adding support for circuits with capacitors and inductors, requiring calculations with complex numbers (impedance).

    Dependent Sources: Incorporating voltage-controlled and current-controlled sources for more advanced problems.

    More Topologies: Adding a wider variety of circuit layouts for each analysis method.

    Interactive Diagrams: Highlighting the relevant parts of the circuit diagram as the user goes through the solution steps.

    Random Problem Generation: A button to generate a new problem with random component values.
