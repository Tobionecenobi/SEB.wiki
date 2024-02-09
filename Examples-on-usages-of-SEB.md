# The different formats an equation can be printed in

This tutorial guides you through the process of creating a diblock copolymer model and evaluating its form factor using the SEB library in C++. A diblock copolymer consists of two polymer blocks, A and B, connected together. Understanding the form factor is crucial for analyzing the scattering properties of polymers.

### Prerequisites

Ensure you have the SEB library installed and configured in your development environment.

### Step 1: Include Headers

First, include the standard C++ and SEB headers in your program:

```cpp
#include<iostream>      // Standard C++ IO
#include "SEB.hpp"      // SEB functionality
```

### Step 2: Setup the Program Structure

Define the main function where we'll construct our polymer model and evaluate its form factor:

```cpp
int main() {
    try {
        // Program implementation will go here
    }
    catch (...) {
        // Error handling
    }
}
```

### Step 3: Create the World

The `World` object serves as the container for all entities in our model:

```cpp
World w;
```

### Step 4: Define the Diblock Copolymer

Create a diblock copolymer by first adding a Gaussian polymer block A, then linking a second Gaussian polymer block B to A:

```cpp
GraphID diblock = w.Add(new GaussianPolymer(), "A");
w.Link(new GaussianPolymer(), "B.end1", "A.end2");
```

Name the diblock structure for future reference:

```cpp
w.Add(diblock, "diblock");
```

### Step 5: Evaluate the Form Factor

Obtain the expression for the form factor of the diblock copolymer and convert it to various formats for use:

```cpp
ex Fexpression = w.FormFactor("diblock");

string F       = to_string(Fexpression);
string Fcform  = to_string_cform(Fexpression);
string Fpython = to_string_python(Fexpression);
string Flatex  = to_string_latex(Fexpression);
```

### Step 6: Output the Results

Print the form factor in different formats for analysis and visualization:

```cpp
cout << "Form Factor string\n" << F << endl << endl;
cout << "Form Factor string for C/C++\n" << Fcform << endl << endl;
cout << "Form Factor string for Python\n" << Fpython << endl << endl;
cout << "Form Factor string for LaTeX\n" << Flatex << endl << endl;
```

The following is the output:
```
Form Factor string
2*((-1+exp(-Rg_A^2*q^2))*Rg_A^(-2)*(-1+exp(-Rg_B^2*q^2))*beta_A*beta_B*Rg_B^(-2)*q^(-4)+(-1+exp(-Rg_B^2*q^2)+Rg_B^2*q^2)*beta_B^2*Rg_B^(-4)*q^(-4)+(-1+exp(-Rg_A^2*q^2)+Rg_A^2*q^2)*Rg_A^(-4)*beta_A^2*q^(-4))*(beta_A^2+beta_B^2+2*beta_A*beta_B)^(-1)

Form Factor string for C/C++
2.0*( ( exp(-(Rg_A*Rg_A)*(q*q))-1.0)/(Rg_A*Rg_A)*( exp(-(Rg_B*Rg_B)*(q*q))-1.0)*beta_A*beta_B/(Rg_B*Rg_B)/((q*q)*(q*q))+( exp(-(Rg_B*Rg_B)*(q*q))+(Rg_B*Rg_B)*(q*q)-1.0)*(beta_B*beta_B)/((Rg_B*Rg_B)*(Rg_B*Rg_B))/((q*q)*(q*q))+( exp(-(Rg_A*Rg_A)*(q*q))+(Rg_A*Rg_A)*(q*q)-1.0)/((Rg_A*Rg_A)*(Rg_A*Rg_A))*(beta_A*beta_A)/((q*q)*(q*q)))/( (beta_A*beta_A)+(beta_B*beta_B)+2.0*beta_A*beta_B)

Form Factor string for Python
2*((-1+exp(-Rg_A**2*q**2))*Rg_A**(-2)*(-1+exp(-Rg_B**2*q**2))*beta_A*beta_B*Rg_B**(-2)*q**(-4)+(-1+exp(-Rg_B**2*q**2)+Rg_B**2*q**2)*beta_B**2*Rg_B**(-4)*q**(-4)+(-1+exp(-Rg_A**2*q**2)+Rg_A**2*q**2)*Rg_A**(-4)*beta_A**2*q**(-4))*(beta_A**2+beta_B**2+2*beta_A*beta_B)**(-1)

Form Factor string for LaTeX
2 \frac{\frac{ {(-1+\exp(- R_{g_{A}}^{2} q^{2}))} {(-1+\exp(- R_{g_{B}}^{2} q^{2}))} \beta_{A} \beta_{B}}{ R_{g_{A}}^{2} R_{g_{B}}^{2} q^{4}}+\frac{ {(-1+\exp(- R_{g_{B}}^{2} q^{2})+ R_{g_{B}}^{2} q^{2})} \beta_{B}^{2}}{ R_{g_{B}}^{4} q^{4}}+\frac{ {(-1+\exp(- R_{g_{A}}^{2} q^{2})+ R_{g_{A}}^{2} q^{2})} \beta_{A}^{2}}{ R_{g_{A}}^{4} q^{4}}}{\beta_{A}^{2}+\beta_{B}^{2}+2  \beta_{A} \beta_{B}}

```

### Alternative for step 5 and step 6
Instead of usings SEB's ***to string*** functions one can also use ginacs formatting:
```cpp
cout << "\nForm Factor (default ginac output) --------------------------------------\n";
cout <<  dflt << Fexpression << endl;
    
cout << "\nForm Factor (latex formatted) -------------------------------------------\n";
cout <<  latex << Fexpression << endl;

cout << "\nForm Factor (c formatted) -----------------------------------------------\n";
cout <<  csrc << Fexpression << endl;

cout << "\nForm Factor (Python) ----------------------------------------------------\n";
cout <<  python << Fexpression << endl;
``` 

### Conclusion
This example demonstrates how an equation can be printed out in different formats. 

---

# Numerical Evaluation of an equation with SEB

This guide demonstrates the process of numerically evaluating the form factor of a diblock copolymer using the SEB library in C++. It covers how to substitute symbols with numbers and evaluate the form factor for specific parameters and q values.

### Prerequisites

Make sure the SEB library is correctly installed in your development setup.

### Step 1: Include Necessary Headers

Start by including the essential C++ and SEB headers:

```cpp
#include<iostream> // Standard C++ IO
#include "SEB.hpp"  // SEB functionality
```

### Step 2: Initialize the Program

Set up the main function for the polymer model construction and form factor evaluation:

```cpp
int main() {
    try {
        // Implementation goes here
    }
    catch (const SEBException& e) {
        // Error handling
        std::cout << e; // Print error details
    }
}
```

### Step 3: Create the Diblock Copolymer

Initialize a `World` object and define a diblock copolymer by linking two Gaussian polymers:

```cpp
World w("World");
GraphID diblock = w.Add(new GaussianPolymer(), "A");
w.Link(new GaussianPolymer(), "B.end1", "A.end2");
w.Add(diblock, "diblock");
```

### Step 4: Obtain the Form Factor Expression

Extract the expression for the form factor of the diblock copolymer:

```cpp
ex F = w.FormFactor("diblock");
cout << "Form Factor(q; Rg_A, Rg_B, beta_A, beta_B)= " << F << "\n";
```

### Step 5: Substitute Symbols with Numerical Values

Prepare parameters and assign numerical values to them:

```cpp
ParameterList params;
w.setParameter(params, "beta_A", 1);
w.setParameter(params, "beta_B", 1);
w.setParameter(params, "Rg_A", 1);
w.setParameter(params, "Rg_B", 2);
```

### Step 6: Evaluate the Form Factor Numerically

Perform numerical evaluations of the form factor for a single q value and a vector of q values:

```cpp
double q = 0.1;
cout << "Form Factor= " << w.Evaluate(F, params, q) << "\n";

DoubleVector qvec = w.logspace(0.01, 10.0, 20);
DoubleVector Intensity = w.Evaluate(F, params, qvec);
for (int i = 0; i < qvec.size(); i++)
    cout << qvec[i] << " " << Intensity[i] << "\n";
```

### Step 7: Save Evaluation Results to a File

Demonstrate how to evaluate the form factor over a range of q values and save the results:

```cpp
DoubleVector qvec2 = w.logspace(0.01, 10.0, 1000);
w.Evaluate(F, params, qvec2, "formfactor_diblock.q", "Form factor of a diblock copolymer.");
```

### Conclusion
This tutorial detailed the process of numerically evaluating the form factor of a diblock copolymer using the SEB library. By adjusting the parameters, users can explore the effects of different structural and physical properties on the form factor.

---
# Modeling a Random Walk Polymer Chain and retrieving its form factor and radius of gyration with SEB

This tutorial demonstrates how to create a random walk polymer model by connecting multiple rods end-to-end, calculate its form factor, and determine the radius of gyration using the SEB library in C++. 

### Prerequisites

You should have the SEB library installed.

### Step 1: Include Headers

Include the necessary standard and SEB headers:

```cpp
#include<iostream> // Standard C++ IO
#include "SEB.hpp"  // SEB functionality
```

### Step 2: Initialize the Program

Define the `main` function to set up your polymer model:

```cpp
int main() {
    // Implementation details follow
}
```

### Step 3: Construct the Random Walk Polymer

Initialize a `World` object and start building the polymer chain:

```cpp
World w;

// Define the first rod
GraphID rw = w.Add(new ThinRod(), "R1", "rod");

// Link 100 rods end-to-end
int N = 100;
for (int i = 2; i <= N; i++) {
    string now = "R" + to_string(i);
    string last = "R" + to_string(i - 1);
    w.Link(new ThinRod(), now + ".end1", last + ".end2", "rod");
}

// Name the polymer chain
w.Add(rw, "RandomWalkRods");
```

### Step 4: Retrieve Form Factor and Radius of Gyration

Get the form factor expression for the polymer and specify parameters like excess scattering length and rod length:

```cpp
ex F = w.FormFactor("RandomWalkRods");

ParameterList params;
w.setParameter(params, "beta_rod", 1);
w.setParameter(params, "L_rod", sqrt(12)); // To make Rg^2 = 1
```

Calculate the radius of gyration squared for the polymer:

```cpp
ex Rg2expression = w.RadiusOfGyration2("RandomWalkRods");
double Rg2value = w.Evaluate(Rg2expression, params);
```

### Step 5: Evaluate and Save Form Factor

Choose a set of q-values and evaluate the form factor for both the random walk polymer and a Gaussian polymer chain, saving the results to files:

```cpp
DoubleVector qvec = w.logspace(0.01, 10.0, 200);
w.Evaluate(F, params, qvec, "formfactor_rwrods.q", "Form factor of 100 end-to-end linked rods. L=0.1");

// Define and evaluate a Gaussian polymer chain as a comparison
GraphID poly = w.Add(new GaussianPolymer(), "Polymer");
ex Fpoly = w.FormFactor("Polymer");
w.setParameter(params, "beta_Polymer", 100);
w.setParameter(params, "Rg_Polymer", sqrt(Rg2value));
w.Evaluate(Fpoly, params, qvec, "formfactor_polymer.q", "Form factor of single Gaussian polymer chain");
```

### Conclusion

This tutorial walked you through the process of modeling a random walk polymer chain using the SEB library, calculating its form factor, and determining its radius of gyration.

---

## Using the Print Functionality to Understand Complex Structures in SEB

This tutorial explains how to build complex polymer structures in the SEB library and utilize the print function to explore these structures. The example will create a 5-chain of stars, with each star comprising four diblock copolymer arms.

### Prerequisites

Ensure the SEB library is installed in your environment. You should have a basic understanding of C++ programming.

### Step 1: Include Necessary Headers

Start by including the standard C++ IO header and the SEB functionality header:

```cpp
#include<iostream>
#include "SEB.hpp"
```

### Step 2: Initialize the Program

Set up the `main` function where you will define and link your polymer structures:

```cpp
int main() {
    try {
        // Implementation will go here.
    } catch (const SEBException& e) {
        std::cout << e; // Error handling
    }
}
```

### Step 3: Build the Chain of Stars

Create the initial diblock copolymer, then construct a star by linking four diblock copolymers at a central point. Finally, link five stars to form a chain:

```cpp
World w = World("w");

// Define diblock copolymer
GraphID diblock = w.Add(new GaussianPolymer(), "polyA");
w.Link(new GaussianPolymer(), "polyB.end1", "polyA.end2");

// Define and link star components
GraphID star = w.Add(diblock, "diblock1");
w.Link(diblock,"diblock2:polyA.end1", "diblock1:polyA.end1");
w.Link(diblock,"diblock3:polyA.end1", "diblock1:polyA.end1");
w.Link(diblock,"diblock4:polyA.end1", "diblock1:polyA.end1");

// Link stars to form a chain
GraphID chain = w.Add(star, "star1");
w.Link(star,"star2:diblock1:polyB.end2", "star1:diblock3:polyB.end2");
w.Link(star,"star3:diblock1:polyB.end2", "star2:diblock3:polyB.end2");
w.Link(star,"star4:diblock1:polyB.end2", "star3:diblock3:polyB.end2");
w.Link(star,"star5:diblock1:polyB.end2", "star4:diblock3:polyB.end2");

// Name the final structure
w.Add(chain, "chain");
```

### Step 4: Use the Print Function to Explore the Structure

After building the structure, use the `printLinks`, `printGraphIDs`, and `folderprint` functions to visualize the links between components, the IDs of graph elements, and the hierarchical organization of the structure, respectively:

```cpp
cout << "Links in the world" << endl;
w.printLinks();

cout << "Graph IDs" << endl; 
w.printGraphIDs();

cout << "Structure tree with sub-units as leafs in folder format" << endl;
w.folderprint("chain");
```

### Output Explanation

The output provides a detailed view of how different parts of the structure are connected:

- **Links in the world:** Shows all the connections between different parts of the polymers, indicating how diblock copolymers are linked to form stars and how stars are linked to form the chain.
```
Links in the world
                                        polyA.end2<--->polyB.end1
                               diblock1:polyA.end1<--->diblock2:polyA.end1
                               diblock1:polyA.end1<--->diblock3:polyA.end1
                               diblock1:polyA.end1<--->diblock4:polyA.end1
                         star1:diblock3:polyB.end2<--->star2:diblock1:polyB.end2
                         star2:diblock3:polyB.end2<--->star3:diblock1:polyB.end2
                         star3:diblock3:polyB.end2<--->star4:diblock1:polyB.end2
                         star4:diblock3:polyB.end2<--->star5:diblock1:polyB.end2
```
- **Graph IDs:** Lists the unique identifiers assigned to each component and sub-component within the structure, illustrating the composition hierarchy.
```
Graph IDs
1 -> polyA polyB 
2 -> diblock1(1) diblock2(1) diblock3(1) diblock4(1) 
3 -> star1(2) star2(2) star3(2) star4(2) star5(2) 
4 -> chain(3)
```
- **Structure tree with sub-unit leafs as a folder format:** Visualizes the entire structure in a tree format, similar to a directory structure, providing a clear and intuitive understanding of the complex assembly.
```
Structure tree with sub-units as leafs in folder format
├──chain
│   ├──star1
│   │   ├──diblock1
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock2
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock3
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   └──diblock4
│   │       ├──polyA
│   │       └──polyB
│   ├──star2
│   │   ├──diblock1
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock2
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock3
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   └──diblock4
│   │       ├──polyA
│   │       └──polyB
│   ├──star3
│   │   ├──diblock1
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock2
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock3
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   └──diblock4
│   │       ├──polyA
│   │       └──polyB
│   ├──star4
│   │   ├──diblock1
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock2
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   ├──diblock3
│   │   │   ├──polyA
│   │   │   └──polyB
│   │   └──diblock4
│   │       ├──polyA
│   │       └──polyB
│   └──star5
│       ├──diblock1
│       │   ├──polyA
│       │   └──polyB
│       ├──diblock2
│       │   ├──polyA
│       │   └──polyB
│       ├──diblock3
│       │   ├──polyA
│       │   └──polyB
│       └──diblock4
│           ├──polyA
│           └──polyB
```
### Conclusion

This tutorial demonstrates how to build a complex polymer structure in SEB and use the print function to gain detailed insights into its composition and organization. By visualizing the structure's components and their connections, researchers can better understand the structures's architecture.