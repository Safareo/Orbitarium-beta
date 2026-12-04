# Contributing to Orbitarium

Thank you for your interest in contributing. Orbitarium is at version 0.10-Beta, the very first version, so the code, options, and structure are still changing. This document describes how to propose changes and what is expected of them.

## License

Orbitarium is released under the BSD 3-Clause License. By submitting a contribution you agree that it is licensed under the same terms, and you confirm that you have the right to submit it. Do not submit code that you did not write unless its license is compatible with BSD 3-Clause, and say where it came from in the pull request description.

## Reporting bugs

Open an issue and include:

- What you expected and what happened instead
- Your operating system, GPU, driver version, and Python version
- The exact command you ran, including any options
- The full error output, if there is any
- For physics problems, the output of the C++ tracker or the window title values at the point where things went wrong

Shader compile errors are the most useful reports when they include the full compiler message. Because this is a beta, reports from a wide range of hardware and drivers are especially valuable.

## Suggesting changes

Open an issue before starting large work, such as a new lattice type, a new element, or a change to the integrator. This avoids duplicated effort and lets the design be discussed first.

## Pull requests

1. Fork the repository and create a branch from the main branch.
2. Keep each pull request focused on one change.
3. Describe what changed and why, and how you verified it.
4. Make sure the project still runs and that the physics checks below still pass.

## Project conventions

- The code contains no comments. Make the code clear through naming and structure instead.
- No emojis anywhere in code, documentation, or commit messages.
- The look of the machine is realistic and plain. Do not add decorative or stylised effects.
- Rendering uses signed distance fields and ray marching only. Do not introduce polygon meshes for the machine.
- Geometry constants live in `orbitarium/lattice.py`. The shader receives them as uniforms, and the C++ tracker mirrors them. If you change a value or add a parameter, update all three so the drawn machine and the physics stay identical.
- Python follows PEP 8. C++ targets C++17 and should compile cleanly with `-Wall`.
- Physics changes must be implemented in both the Python engine and the C++ tracker so they continue to agree.

## Checking physics changes

There is no automated test suite yet. Before submitting a change that touches the physics, run both implementations with the same settings and confirm that they agree and behave sensibly.

- The reference particle stays within about a millimetre of the design orbit with the RF voltage set to zero.
- With the default settings, all particles survive a ramp from 3 to 8 GeV, apart from at most a few.
- Energy gain per turn equals the number of cavities times the cavity voltage times the sine of the synchronous phase.
- Python and the C++ tracker give matching kinetic energy and dipole field at the same turn.

For example:

    g++ -O2 -std=c++17 -o orbitarium_tracker tracker/src/main.cpp
    ./orbitarium_tracker --turns 500 --report 50

Tests are welcome. A pull request that adds a test suite for the checks above would be well received.

## Checking rendering changes

Run the application and check the following:

- The shader compiles without warnings on your hardware.
- The cutaway view and the normal view both render correctly.
- Bunches line up with the magnets and the beam pipe through all parts of the ring, including cell boundaries.
- Frame rate stays usable at the default window size.

Include a screenshot in the pull request for any visible change.

## Commit messages

Use a short imperative summary line, for example "Fix quadrupole fringe field sign". Add a body when the reason for the change is not obvious.

## Code of conduct

Be respectful and constructive. Focus on the work. Harassment or personal attacks are not acceptable and may result in removal from the project.
