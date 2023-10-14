## Getting Started with SEB

### Prerequisites

1. **Operating System**: SEB is primarily designed for Linux. It has not been tested on macOS or Windows. Windows users are advised to utilize the *Windows Subsystem for Linux* (WSL) for a Linux-like environment.

2. **Dependencies**: 
   - Ensure you have a C++ compiler installed on your system.
   - Install the [GiNaC](https://www.ginac.de/Download.html) symbolic manipulation library for C++.

### Installation

1. Clone the SEB repository:
   ```bash
   git clone https://github.com/Tobionecenobi/SEB.git
   ```
2. To utilize SEB in your C++ program, include the library at the beginning of your source file:
   ```cpp
   #include "PATH_TO_SEB_DIRECTORY/SEB.h"
   ```

   Replace `PATH_TO_SEB_DIRECTORY` with the actual path to the directory containing `SEB.h`.

### Basic Usage

1. **Creating a World**: Initiate your SEB journey by creating a 'world' object.
   ```cpp
   World world = World("world");
   ```

2. **Adding a Building Block**: Begin by adding a building block to your world. As of now, there's a random walk polymer available:
   ```cpp
   graphID g = world.add(new RWpolymer(), "poly1");
   ```

3. **Linking Building Blocks**: Upon adding a polymer, it receives an id `g`. To link another polymer to it:
   ```cpp
   world.addAndLink(new RWpolymer(), "poly2.end1", "poly1.end2");
   ```

   Note: Polymers have two endpoints named "end1" and "end2". In the example above, `poly2`'s "end1" is linked to `poly1`'s "end2". It's crucial to understand that you **cannot link building blocks that are already added** to the world. This design choice is intentional to avoid loop formations within structures.

4. **Forming a Structure**: After linking building blocks, you can define them as a distinct structure.
   ```cpp
   graphID g2 = worldb.add(g, "twoPolymers");
   ```

5. **Deriving the Form Factor**: To obtain the symbolic form factor equation:
   ```cpp
   ex formFactor = pow(worldb.betaSum("brush", 2, 2),-2)*worldb.getFormFactor("brush", 2, 2);
   cout << latex;
   cout << formFactor << endl;
   ```

   This provides the form factor in LaTeX format. For alternative formats, refer to the [GiNaC tutorial](https://www.ginac.de/tutorial/#Expression-output). Python format, for instance, can be accessed using:
   ```cpp
   cout << python;
   ```