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

---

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

---

### `GraphID World::Add(SubUnit *sub, subName name, string tag)`

**Description:**  
Adds a new sub unit that is not connected to anything. Thus, it receives its own graphID.

**Parameters:**  
- `sub (SubUnit*)`: A pointer to an uninitialized sub-unit object class. The method initializes it.
- `name (subName)`: A string for naming the sub-unit.
- `tag (string)`: A string for grouping identical sub-units together.

**Return Value:**  
Returns a `GraphID` that represents the unique graph identifier for the newly added sub-unit.

**Exceptions:**  
- Throws `SEBException` if the `name` or `tag` contains bad symbols.
- Throws `SEBException` if the `name` already exists in the world.
- Throws `SEBException` if the provided `sub` pointer does not point to a valid sub-unit.
- Any exception is caught, enriched with the call stack information, and re-thrown.
---
---
### `GraphID World::Add(string subtype, subName name, string tag)`

**Description:**  
This overloaded `Add` function serves as a helper to add a new sub-unit to the 'World' object. It simplifies the process by allowing the creation and addition of a sub-unit based on its type, name, and an optional tag. The function internally creates a sub-unit of the specified `subtype` and then proceeds with the addition process.

**Parameters:**  
- `subtype (string)`: The type of the sub-unit to be created and added.
- `name (subName)`: The name to be associated with the sub-unit.
- `tag (string)`: An optional tag for additional identification of the sub-unit.

**Return Value:**  
Returns a `GraphID`, which is a unique identifier for the newly added graph.

**Implementation Details:**  
- The function begins by creating a sub-unit using the `CreateSubunit` function, passing `subtype` as an argument.
- It then calls the original `Add` function with the newly created sub-unit, `name`, and `tag` as arguments.
- The original `Add` function handles all the checks and processes involved in adding the sub-unit to the 'World'.
- The `GraphID` of the newly added graph is returned as the function result.

---

---


---

---
### `GraphID World::Add(GraphID gid, structName name)`

**Description:**  
This function is designed to add a new structure to the 'World'. A structure is conceptualized as a collection of connected sub-units, assigned under a new unique name. The function facilitates the expansion of the world by enabling the addition of structures, which can be further linked to create larger constructs. Note that it is not possible to directly add and link a sub-unit to a structure; however, a single sub-unit can be encapsulated within a structure and then linked.

**Parameters:**  
- `gid (GraphID)`: The identifier of an existing graph in the world to which the new structure is to be associated.
- `name (structName)`: A unique name to identify this new structure.

**Return Value:**  
Returns a new `GraphID`, which serves as a unique identifier for the newly added structure.

**Exceptions:**  
- Throws `SEBException` if the `name` contains invalid symbols.
- Throws `SEBException` if the provided `gid` is not a valid graph identifier.
- Throws `SEBException` if the `name` already exists in the world.
- In the event of an exception, additional call stack information is appended before re-throwing the exception.

**Implementation Details:**  
- The function validates the `name` and `gid` using `GLEX->testnamestring` and `testGraphID`, respectively.
- It checks if the `name` is already in use in the world.
- Creates a new `Structure` object with the provided `name`, `gid`, and `GLEX`.
- Increments the `totalNumberofGraphs`.
- Updates `subGraphs`, `nameCatalog`, and `typeCatalog` with the new structure's information.
- The function concludes by returning the `GraphID` of the newly created structure.
---

---

### `GraphID World::Link(SubUnit *sub, refPoint newr, refPoint oldr, string tag)`

**Description:**  
Adds and links a new sub-unit to an existing sub-unit, thus growing the graph by one sub-unit. The new sub-unit is then linked to the existing (old) sub-unit by the two reference points.

**Parameters:**  
- `sub (SubUnit*)`: The pointer to an uninitialized sub-unit object.
- `newr (refPoint)`: Has the form `name.ref`. `name` is given to the new sub-unit, and `ref` has to be a well-defined reference point on that type of sub-unit given by `*sub`.
- `oldr (refPoint)`: Has the form `name.ref`. `name` has to already exist in the world, and `ref` has to be a well-defined reference point on that sub-unit.
- `tag (string)`: An optional string used for defining groups of identical sub-units.

**Return Value:**  
Returns a `GraphID` which is the same for the new and old sub-units.

**Exceptions:**  
Raises `SEBException` if:
- There are bad symbols in the sub-unit's name or tag.
- The `newname` already exists in the world.
- The `oldname` doesn't exist in the world.
- The provided reference points aren't valid for their respective sub-units.
- Necessary specifications for distributed reference points aren't provided.

---
---
### `GraphID World::Link(string subtype, refPoint newr, refPoint oldr, string tag)`

**Description:**  
This helper function is specifically designed for linking a new sub-unit, created with a specified `subtype`, to another existing sub-unit in the 'World'. It simplifies the linking process by handling the creation of the sub-unit and then establishing a connection between the new and existing sub-units using designated reference points. The function is restricted to linking sub-units only and does not facilitate direct linking to structures. 

**Parameters:**  
- `subtype (string)`: The type of the new sub-unit to be created.
- `newr (refPoint)`: The reference point on the newly created sub-unit.
- `oldr (refPoint)`: The reference point on the existing sub-unit in the world.
- `tag (string)`: An optional tag for additional identification of the new sub-unit.

**Return Value:**  
Returns a `GraphID`, indicating the identifier of the graph to which the new sub-unit is linked.

**Implementation Details:**  
- Initiates by creating a new sub-unit of the given `subtype` using the `CreateSubunit` function.
- Proceeds to link this newly created sub-unit to an existing sub-unit, identified by `oldr`, using the `Link` method.
- The original `Link` method is responsible for all validations and the establishment of the connection between the new and existing sub-units.
- The function concludes by returning the `GraphID` associated with the established link.
---
---

### `GraphID World::Link(GraphID gid, refPoint r1, refPoint r2)`

**Description:**  
Grows a structure by linking the structure in `gid` to it. Instead of a subunit pointer, the method takes a `graphID`. The first reference point `r1` has a structure format `mystructure:..:sub-unit.refpoint` such that the new structure is named `mystructure`. The second reference point `r2` is of the form `structure:..:sub-unit.refpoint` and should already exist in a previously defined structure.

**Parameters:**  
- `gid (GraphID)`: The graph ID of the structure to be linked.
- `r1 (refPoint)`: Represents the structure format `mystructure:..:sub-unit.refpoint` where `mystructure` will be the name of the new structure.
- `r2 (refPoint)`: Represents the existing structure format `structure:..:sub-unit.refpoint`.

**Return Value:**  
Returns a `GraphID` which is the same for the new and old structures.

**Exceptions:**  
Raises `SEBException` if:
- The supplied `gid` is not valid.
- The names of structures at the highest level aren't valid or already exist.
- There's an error in the path syntax of `r1` or `r2`.
- There's a mismatch in the graph IDs internally.

---
---

### `ReferencePointList World::findpath(string name1, string name2, bool check)`

**Description:**  
Finds a path inside a given structure. The path is between two fully specified sub-units and potentially reference points. Paths always exist and are unique because of the construction. They exist because the searches are rooted at the same level in the structure, and everything is connected at every level. Paths are unique because with `addAndLink`, graphs and structures grow by adding leaves to an existing graph, thus loops can never form by construction. The function uses a stack-based breadth-first search algorithm.

**Detailed Path Explanation:**  
1. **CASE 1: Path between two reference points:**  
    Paths are alternating sequences of jumps across sub-units/structures (->) connecting two reference points on the same sub-unit/structure and jumps across links (<->).  

2. **CASE 2: Path between a reference point and a structure/sub-unit:**  
    The search is seeded with the starting reference point and terminates when a structure containing the target sub-unit is found. Additional path searches between these are required to resolve the structural scattering terms in terms of their substructures/subunits.

3. **CASE 3: Path between a pair of structures/sub-units:**  
    The search is seeded with all reference points within a structure and terminates when a structure containing the target sub-unit is found.

**Parameters:**  
- `name1 (string)`: Represents the starting point of the search. It can be a reference point or a name of a structure/sub-unit.
- `name2 (string)`: Represents the termination point of the search. It can be a reference point or a name of a structure/sub-unit.
- `check (bool)`: Optional. When set to `true`, it verifies the syntax of `name1` and `name2`.

**Return Value:**  
Returns a `ReferencePointList` that represents the path from `name1` to `name2`.

**Exceptions:**  
Raises `SEBException` if:
- Both search paths don't start in the same structure.
- There's a syntax error in `name1` or `name2`.
- No path is found between the given names.

---
---

### `ReferencePointList World::Path(refPoint r1, refPoint r2, int depth, bool doCheck)`

**Description:**  
Provides paths between pairs of reference points at a user-specified depth. The path is specified at the same height as the two starting reference points. This function is not used by SEB.

**Parameters:**  
- `r1 (refPoint)`: The starting reference point.
- `r2 (refPoint)`: The termination reference point.
- `depth (int)`: Specifies the depth at which the path should be considered. 
- `doCheck (bool)`: Optional. When set to `true`, it verifies the syntax of `r1` and `r2`.

**Return Value:**  
Returns a `ReferencePointList` that represents the path from `r1` to `r2` at the specified depth.

**Exceptions:**  
Raises `SEBException` if:
- Both reference points aren't in the same structure/reference point.
- Depth is negative.
- A name in the reference points doesn't exist in the world.
- There's an issue with the starting or ending reference point.
- An internal error occurs.

---
---

### `ex World::PhaseFactor(refPoint r1, refPoint r2, int depth, int varForm)`

**Description:**  
Provides a user front end for generating the phase factor between two given reference points. Both \( r1 \) and \( r2 \) should start at the same level in the structure, ensuring they share a prefix.

**Parameters:**  
- `r1 (refPoint)`: The starting reference point.
- `r2 (refPoint)`: The termination reference point.
- `depth (int)`: Specifies the depth at which the phase factor should be considered. 
- `varForm (int)`: Specifies the form in which the phase factor should be represented.

**Return Value:**  
Returns an `ex` that represents the phase factor between `r1` and `r2` at the specified depth.

**Exceptions:**  
Raises `SEBException` if:
- Both reference points aren't in the same structure/reference point.
- Depth is negative.
- A name in the reference points doesn't exist in the world.
- There's an issue with the starting or ending reference point.

---
---

### `ex World::FormFactorAmplitude(refPoint ref, int depth, int varForm)`

**Description:**  
Provides a user front end for generating form factor amplitudes for a specified reference point. The method returns a normalized scattering expression.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the form factor amplitude should be considered. 
- `varForm (int)`: Specifies the form in which the form factor amplitude should be represented.

**Return Value:**  
Returns an `ex` that represents the normalized scattering expression for the specified reference point.

**Exceptions:**  
Raises `SEBException` if:
- Depth is negative.
- A name in the reference point doesn't exist in the world.
- The string doesn't specify a reference point.
- There's an issue with the reference point.

---
---

### `ex World::FormFactorAmplitude_Unnormalized(refPoint ref, int depth, int varForm)`

**Description:**  
Provides a user front end for generating unnormalized form factor amplitudes for a specified reference point. The method returns the scattering expression weighted by beta, but it doesn't normalize by dividing by the sum of beta values.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the form factor amplitude should be considered. 
- `varForm (int)`: Specifies the form in which the form factor amplitude should be represented.

**Return Value:**  
Returns an `ex` that represents the unnormalized scattering expression for the specified reference point.

**Exceptions:**  
Raises `SEBException` if:
- Depth is negative.
- A name in the reference point doesn't exist in the world.
- The string doesn't specify a reference point.
- There's an issue with the reference point.

---
---

### `ex World::FormFactor(structName myself, int depth, int varForm)`

**Description:**  
Provides a user front end for generating form factors for a specified structure or sub-unit. Everything is weighted by beta factors and normalized by the square of the sum of beta values.

**Parameters:**  
- `myself (structName)`: The name of the structure or sub-unit for which the form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered. 
- `varForm (int)`: Specifies the form in which the form factor should be represented.

**Return Value:**  
Returns an `ex` that represents the normalized scattering expression for the specified structure or sub-unit.

**Exceptions:**  
Raises `SEBException` if:
- The given name contains a colon or period, indicating it's not a valid structure or sub-unit name.
- The name doesn't exist in the world.
- Depth is negative.

---
---

### `ex World::FormFactor_Unnormalized(string myself, int depth, int varForm)`

**Description:**  
Provides a user front end for generating form factors for a specified structure or sub-unit. Everything is weighted by beta factors, but the result is not normalized.

**Parameters:**  
- `myself (string)`: The name of the structure or sub-unit for which the form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered. 
- `varForm (int)`: Specifies the form in which the form factor should be represented.

**Return Value:**  
Returns an `ex` that represents the beta-weighted scattering expression for the specified structure or sub-unit.

**Exceptions:**  
Raises `SEBException` if:
- The given name contains a colon or period, indicating it's not a valid structure or sub-unit name.
- The name doesn't exist in the world.
- Depth is negative.

---
---

### `ex World::PhaseFactorX(refPoint r1, refPoint r2, int depth)`

**Description:**  
Provides a user front end for generating the phase factor between two given reference points. In this version, variables within the equation are substituted with the symbol \( x \) using the `XVAR` representation.

**Parameters:**  
- `r1 (refPoint)`: The first reference point.
- `r2 (refPoint)`: The second reference point.
- `depth (int)`: Specifies the depth at which the phase factor should be considered.

**Return Value:**  
Returns an `ex` that represents the phase factor between the specified reference points, where variables in the equation are represented by the symbol \( x \).

---
---

### `ex World::PhaseFactorGeneric(refPoint r1, refPoint r2, int depth)`

**Description:**  
Provides a user front end for generating the phase factor between two given reference points. In this version, the whole equation is substituted with the symbol \( \psi \) using the `GENERIC` representation. Both `r1` and `r2` should start at the same level in the structure, and thus share the same prefix.

**Parameters:**  
- `r1 (refPoint)`: The first reference point.
- `r2 (refPoint)`: The second reference point.
- `depth (int)`: Specifies the depth at which the phase factor should be considered.

**Return Value:**  
Returns an `ex` that represents the phase factor between the specified reference points, where the entire equation is represented by the symbol $\psi$ in the `GENERIC` representation.

---
---

### `ex World::FormFactorAmplitudeX(refPoint ref, int depth)`

**Description:**  
Provides a user front end for generating form factor amplitudes for a specified reference point. In this version, variables within the equation are substituted with the symbol \( x \) using the `XVAR` representation.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the form factor amplitude should be considered.

**Return Value:**  
Returns an `ex` that represents the form factor amplitude for the specified reference point, where variables in the equation are represented by the symbol \( x \).

---
---

### `ex World::FormFactorAmplitudeGeneric(refPoint ref, int depth)`

**Description:**  
Provides a user front end for generating form factor amplitudes for a specified reference point. In this version, the whole equation is substituted to "A" using the `GENERIC` representation.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the form factor amplitude should be considered.

**Return Value:**  
Returns an `ex` that represents the form factor amplitude for the specified reference point, with the whole equation represented by the symbol "A".

---
---

### `ex World::FormFactorAmplitudeX_Unnormalized(refPoint ref, int depth)`

**Description:**  
Provides a user front end for generating unnormalized form factor amplitudes for a specified reference point using the `XVAR` representation. In this version, the variables in the whole equation are substituted with an "x".

**Parameters:**  
- `ref (refPoint)`: The reference point for which the unnormalized form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the form factor amplitude should be considered.

**Return Value:**  
Returns an `ex` that represents the unnormalized form factor amplitude for the specified reference point, with all variables in the equation represented by the symbol "x".

---
---

### `ex World::FormFactorAmplitudeGeneric_Unnormalized(refPoint ref, int depth)`

**Description:**  
Provides a user front end for generating unnormalized form factor amplitudes for a specified reference point using the `GENERIC` representation. In this version, the variables in the entire equation are substituted with the symbol "A".

**Parameters:**  
- `ref (refPoint)`: The reference point for which the unnormalized form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the form factor amplitude should be considered.

**Return Value:**  
Returns an `ex` that represents the unnormalized form factor amplitude for the specified reference point, with all variables in the equation represented by the symbol "A".

---
---

### `ex World::FormFactorAmplitude_Normalization(refPoint ref, int depth)`

**Description:**  
Provides a user front end for generating the normalization factor of the form factor amplitude for a specified reference point. This uses the `BETA` representation to weight everything by beta factors, but the result is unnormalized.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the normalization factor of the form factor amplitude is generated.
- `depth (int)`: Specifies the depth at which the normalization should be considered.

**Return Value:**  
Returns an `ex` that represents the beta-weighted but unnormalized form factor amplitude for the specified reference point.

---
---

### `ex World::FormFactorX(string name, int depth)`

**Description:**  
Provides a user front end for generating form factors for a specified structure or sub-unit using the `XVAR` representation. All variables within the equation are substituted with an \( x \).

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered.

**Return Value:**  
Returns an `ex` that represents the form factor for the specified structure or sub-unit, where all variables are represented by \( x \).

---
---

### `ex World::FormFactorGeneric(string name, int depth)`

**Description:**  
Provides a user front end for generating form factors for a specified structure or sub-unit using the `GENERIC` representation. The entire equation is substituted with an \( F \).

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered.

**Return Value:**  
Returns an `ex` that represents the form factor for the specified structure or sub-unit, where the entire equation is represented by \( F \).

---
---

### `ex World::FormFactorX_Unnormalized(string name, int depth)`

**Description:**  
Provides a user front end for generating unnormalized form factors for a specified structure or sub-unit using the `XVAR` representation. In this method, all variables within the equation are substituted with \( x \).

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the unnormalized form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered.

**Return Value:**  
Returns an `ex` that represents the unnormalized form factor for the specified structure or sub-unit with all variables substituted by \( x \).

---
---

### `ex World::FormFactorGeneric_Unnormalized(string name, int depth)`

**Description:**  
Provides a user front end for generating unnormalized form factors for a specified structure or sub-unit using the `GENERIC` representation. In this method, the entire equation is substituted with \( F \).

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the unnormalized form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered.

**Return Value:**  
Returns an `ex` that represents the unnormalized form factor for the specified structure or sub-unit with the whole equation represented by \( F \).

---
---

### `ex World::FormFactor_Normalization(string name, int depth)`

**Description:**  
Provides a user front end for generating normalization form factors for a specified structure or sub-unit using the `BETA` representation.

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the normalization form factor is generated.
- `depth (int)`: Specifies the depth at which the form factor should be considered.

**Return Value:**  
Returns an `ex` that represents the normalization form factor for the specified structure or sub-unit with respect to the `BETA` weighting.

**Exceptions:**  
Raises `SEBException` if any internal error occurs, such as invalid structure names, negative depth, or any other inconsistency in the provided parameters.

---


## Examples
Practical use cases or snippets to showcase how to use functions or classes.