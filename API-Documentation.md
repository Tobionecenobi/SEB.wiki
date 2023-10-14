# API Documentation

## Classes:

### 1. SEB

**Description:**  
Represents the main class of the library.

**Public Member Functions:**

- `SEB()`:  
  Constructor.

- `void update()`:  
  Updates the state of the SEB object.

- `void add_subunit(Subunit &subunit)`:  
  Adds a subunit to the SEB object.

---¨

### 2. Abstract_subunit

**Description:**  
This class serves as an abstract base class for other subunit and structure classes in the library.

**Public Member Functions:**

- `virtual void update()`:  
  A pure virtual function that needs to be overridden by derived classes.

---

### 3. Subunit

**Description:**  
Represents a subunit in the library.

**Public Member Functions:**

- `Subunit()`:  
  Constructor.

- `void update()`:  
  Updates the state of the subunit.

---

### 4. World

**Description:**  
Represents the world or environment in which structures and subunits exist.

**Public Member Functions:**

- `World()`:  
  Constructor.

- `void update()`:  
  Updates the state of the world.

---

### 5. Structure
**Description:**
A structure is a name assigned to a graph of connected sub-units or structures. The World class keeps track of graphs and their links. Thus, the Structure class contains a name and a graph ID that the name corresponds to. The same type of graph can be used multiple times to define structures, allowing for a natural nesting of structures.

**Public Member Functions:**

- `Structure(structName n, GraphID id, SymbolInterface *GEX)`:
Constructor that initializes the structure with a name, graph ID, and a symbol interface.

- `~Structure()`:
  Destructor.

- `void setName(structName N)`:
  Sets the name of the structure.

- `structName getName()`:
  Returns the name of the structure.

- `GraphID getGraphID()`:
  Gets the ID of the graph inside the structure.

- `list<GraphID>* getSubGraph()`:
  Returns the structures graph ID list.

- `virtual ex Formfactor()`:
  Returns the form factor.

- `virtual ex FormfactorAmplitude(refPoint ref)`:
  Returns the form factor amplitude for a given reference point.

- `virtual ex PhaseFactor(refPoint ref1, refPoint ref2)`:
  Returns the phase factor for two given reference points.

- `bool hasReference(refPoint& ref)`:
  Checks if a given reference point is valid in the context of the structure.

- `void Print()`:
  Prints the name and graph IDs associated with the structure.

## Functions 
Detailed documentation of the functions, their parameters, return values, etc.
## Examples
Practical use cases or snippets to showcase how to use functions or classes.