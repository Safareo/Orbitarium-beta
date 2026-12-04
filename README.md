# Orbitarium 0.10-Beta (Very First Version)

This is version 0.10-Beta, the very first version of Orbitarium. Expect rough edges, and expect behavior, options, and file layout to change between versions. The physics has been checked against a second implementation, but the renderer has had limited testing across GPUs and drivers. Please report problems using the guidelines in CONTRIBUTING.md.

A 3D proton synchrotron simulator. The machine is rendered with signed distance fields and ray marching (no polygons, no meshes), and the beam is tracked with relativistic accelerator physics.

## Requirements

- Python 3.9 or newer
- A GPU and driver with OpenGL 3.3 or newer
- Python packages: numpy, pygame, moderngl
- Optional, for the headless tracker: a C++17 compiler, and CMake 3.10 or newer if you want to use the CMake build

## Run

    pip install -r requirements.txt
    python main.py

### Controls

| Input | Action |
|---|---|
| Left mouse drag | Orbit the camera |
| Mouse wheel | Zoom |
| Space | Pause or resume |
| C | Toggle the cutaway section view |
| F | Follow the reference particle |
| Up / + | Double simulation steps per frame |
| Down / - | Halve simulation steps per frame |
| R | Reset the beam |
| Esc | Quit |

The cutaway removes the top half of the magnets and beam pipe so the bunches can be seen inside the vacuum chamber. With it off, the beam is hidden by the pipe walls.

The window title shows turn number, kinetic energy, dipole field, revolution and RF frequency, rms beam sizes, momentum spread, and surviving particles.

### Command line options

    python main.py [--width N] [--height N] [--bunches N] [--per-bunch N]
                   [--injection-gev X] [--extraction-gev X] [--rf-volts X]
                   [--sync-phase DEG] [--quad-k X] [--dt SECONDS] [--steps N]

| Option | Default | Meaning |
|---|---|---|
| --width, --height | 1280, 720 | Window size |
| --bunches | 4 | Number of bunches. Must divide the harmonic number (8) |
| --per-bunch | 64 | Macroparticles per bunch |
| --injection-gev | 3.0 | Injection kinetic energy |
| --extraction-gev | 8.0 | Flat-top kinetic energy. RF acceleration stops here |
| --rf-volts | 1.0e7 | Peak voltage per cavity |
| --sync-phase | 150.0 | Synchronous phase in degrees |
| --quad-k | 0.35 | Quadrupole strength in 1/m^2 at all energies |
| --dt | 2.0e-10 | Integration time step in seconds |
| --steps | 120 | Integration steps per rendered frame |

## The machine

| Parameter | Value |
|---|---|
| Cells | 16 |
| Bending radius | 16 m |
| Straight section per cell | 4 m |
| Circumference | 164.53 m |
| Dipole field | 0.80 T at 3 GeV, 1.85 T at 8 GeV |
| Quadrupoles | 2 per cell, 0.5 m long, at 1.2 m either side of the straight centre |
| RF cavities | 2, in cells 0 and 8 |
| Harmonic number | 8 |
| Revolution frequency | about 1.77 MHz at injection |
| RF frequency | about 14.2 MHz at injection |
| Beam pipe radius | 80 mm |

Each cell is one straight section followed by one 22.5 degree dipole arc. The ring is a regular 16-sided shape with rounded corners.

## Physics model

- Particles are protons moving in 3D under the Lorentz force, integrated with the relativistic Boris pusher.
- Dipoles apply a uniform vertical field in the arcs. Quadrupoles apply a linear gradient field, focusing horizontally (QF) or vertically (QD).
- Field edges use tanh fringe profiles instead of hard edges.
- Dipole field and quadrupole gradient follow the momentum of the reference particle, so the orbit radius and the focusing strength stay fixed while the beam accelerates.
- RF cavities apply a longitudinal electric field E = (V / L) sin(phi). The RF phase is derived from the reference particle's path length, so the reference crosses each cavity at the synchronous phase. The field frequency is therefore h times the instantaneous revolution frequency.
- The lattice is above transition at injection, so the stable synchronous phase lies between 90 and 180 degrees. The default is 150 degrees. A phase of 30 degrees loses the beam.
- Particles that move more than the pipe radius from the design orbit are lost and removed from the display.
- Space charge, synchrotron radiation, and particle-particle interaction are not modelled.

The rendered geometry is generated from the same lattice constants as the physics, so the particles move through the machine that is drawn.

## Headless tracker

`tracker/` contains a C++ implementation of the same physics. It prints CSV to standard output.

    g++ -O2 -std=c++17 -o orbitarium_tracker tracker/src/main.cpp
    ./orbitarium_tracker --turns 500 --report 50

or with CMake:

    cmake -S tracker -B build
    cmake --build build
    ./build/orbitarium_tracker --turns 500 --report 50

Options: --turns, --report, --bunches, --per-bunch, --injection-gev, --extraction-gev, --rf-volts, --sync-phase, --quad-k, --dt, --seed. Each takes a number.

Output columns: turn, kinetic_gev, dipole_tesla, alive, x_rms_mm, y_rms_mm, delta_rms.

## Known limitations

- The renderer has had limited testing across hardware. Shader compile errors on some drivers are possible.
- Space charge, synchrotron radiation, and particle-particle interaction are not modelled.
- The lattice is fixed. Changing it requires editing `orbitarium/lattice.py` and the matching values in the C++ tracker.
- There is no automated test suite.
- The default RF voltage is higher than a real machine of this size would use, so that the ramp is quick to watch.

## Layout

    main.py                     application entry point
    requirements.txt
    orbitarium/
        constants.py            physical constants
        lattice.py              ring geometry and design orbit
        engine.py               particle tracking
        renderer.py             OpenGL setup and camera
        shaders/
            fullscreen.vert
            scene.frag          SDF scene and ray marcher
    tracker/
        CMakeLists.txt
        src/main.cpp            headless C++ tracker

## Rendering notes

The ring has 16-fold rotational symmetry and mirror symmetry within each cell. The shader folds space into one half-cell, so each cell's geometry is a single SDF evaluation. Dipoles are swept rounded-box profiles along a circular arc. Quadrupoles, RF cavities, pedestals and the pipe are built from rounded boxes and cylinders combined with smooth unions and bored out with subtraction. Particles are drawn as small glows tested against the ray-marched depth, so surfaces occlude them.

