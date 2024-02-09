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
- There's a mismatch in the graph IDs internally.¨'

**Implementation Details:**  
- Validates `gid` and the existence of structure names extracted from `r1` and `r2`.
- Ensures that the paths of `r1` and `r2` down to the sub-unit and reference point are correct.
- Handles the addition of random distributed reference points if specified with a hash tag.
- Creates a new `Structure` with `newname`, `gid`, and `GLEX`.
- Links the new structure to the existing one by updating `subGraphs`, `nameCatalog`, `typeCatalog`, and `links`.
- Verifies that the `GraphID` derived from the new structure's prefix matches the existing one to ensure consistency.
- The function concludes by returning the verified `GraphID`.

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
This function is designed to provide paths between pairs of reference points at a user-specified depth within the same structure or reference point in the 'World'. It is particularly tailored for cases where the path is required at the same hierarchical level as the starting reference points. This function is not utilized by SEB (Structure Exploration Browser), but it offers flexibility for users to query paths at specific depths.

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

**Implementation Details:**  
- Validates the common structure or reference point for `r1` and `r2`, as well as the depth and existence of the structure.
- Handles trivial cases directly, like when `r1` and `r2` are linked, identical, or at zero depth.
- In non-trivial cases, it recursively calls `Path` or `findpath` depending on the structure or sub-unit context.
- The function concatenates paths and adjusts the path list based on the link status of the reference points.
- For sub-units, it simply returns a list containing `r1` and `r2`.
- The function concludes by returning the calculated path or throwing an exception if an internal error occurs.

---
---

### `ex World::PhaseFactor(refPoint r1, refPoint r2, int depth, int varForm)`

**Description:**  
This function provides a user interface to generate the phase factor between two reference points, `r1` and `r2`, within the same structure. Both reference points should start at the same level in the structure, sharing a common prefix. The phase factor is a key concept in structural analysis and this function facilitates its calculation at a specified depth and variable form.

**Parameters:**  
- `r1 (refPoint)`: The first reference point in the structure.
- `r2 (refPoint)`: The second reference point in the structure.
- `depth (int)`: The depth at which the phase factor is to be calculated.
- `varForm (int)`: An integer representing the variable form for the phase factor calculation.

**Return Value:**  
Returns an `ex` object representing the phase factor between `r1` and `r2`.

**Exceptions:**  
- Throws `SEBException` if `r1` and `r2` do not share the same structure or reference point.
- Throws `SEBException` for negative depth values.
- Throws `SEBException` if the structure or reference point is unknown in the world.
- Exceptions include additional call stack information for debugging purposes.

**Implementation Details:**  
- Validates that `r1` and `r2` are in the same structure and that the specified depth is non-negative.
- Checks the existence of the structure or reference point within the world.
- Ensures path syntax is correct for structures.
- Clears any existing data in `betas` and `params` to prepare for new calculations.
- Calls `GenerateRefToRef` to compute the phase factor based on the provided parameters.
- The function concludes by returning the calculated phase factor or throwing an exception if an error occurs.
---
---

### `ex World::FormFactorAmplitude(refPoint ref, int depth, int varForm)`

**Description:**  
This function serves as the user interface for generating form factor amplitudes for a specified reference point within the 'World'. It calculates the normalized scattering expression based on the provided reference point, depth, and variable form. The form factor amplitude is a critical measure in structural analysis, particularly in the context of scattering studies.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is to be calculated.
- `depth (int)`: The depth at which the calculation is performed.
- `varForm (int)`: An integer specifying the variable form used in the calculation.

**Return Value:**  
Returns an `ex` object representing the normalized form factor amplitude for the specified reference point.

**Exceptions:**  
- Throws `SEBException` for negative depth values.
- Throws `SEBException` if the specified name is unknown in the world.
- Throws `SEBException` if the input string does not specify a valid reference point.
- Exceptions include additional call stack information for debugging purposes.

**Implementation Details:**  
- Validates the depth, the existence of the structure or reference point, and checks if the input string specifies a valid reference point.
- For structures, it ensures the correctness of the path syntax.
- Clears any existing data in `betas` and `params` before starting the calculation.
- Uses `GenerateRefToAll` to calculate the form factor amplitude for the given reference point at the specified depth and variable form.
- Normalizes the scattering expression by dividing the calculated form factor amplitude by the beta representation of the same.
- Concludes by returning the normalized form factor amplitude or throwing an exception in case of errors.

---
---

### `ex World::FormFactorAmplitude_Unnormalized(refPoint ref, int depth, int varForm)`

**Description:**  
This function is a user interface for generating the form factor amplitude for a given reference point in the 'World', without normalizing the result. It calculates the beta-weighted form factor amplitude, but unlike the `FormFactorAmplitude` function, it does not divide the result by the sum of beta to normalize it.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is to be calculated.
- `depth (int)`: The depth at which the calculation is performed.
- `varForm (int)`: An integer specifying the variable form used in the calculation.

**Return Value:**  
Returns an `ex` object representing the unnormalized form factor amplitude for the specified reference point.

**Exceptions:**  
- Throws `SEBException` for negative depth values.
- Throws `SEBException` if the specified name is unknown in the world.
- Throws `SEBException` if the input string does not specify a valid reference point.
- Exceptions include additional call stack information for debugging purposes.

**Implementation Details:**  
- Validates the depth, the existence of the structure or reference point, and checks if the input string specifies a valid reference point.
- For structures, it ensures the correctness of the path syntax.
- Clears any existing data in `betas` and `params` before starting the calculation.
- Uses `GenerateRefToAll` to calculate the form factor amplitude for the given reference point at the specified depth and variable form.
- The function differs from `FormFactorAmplitude` as it does not perform normalization by dividing by the sum of beta.
- Concludes by returning the unnormalized form factor amplitude or throwing an exception in case of errors.
---
---

### `ex World::FormFactor(structName myself, int depth, int varForm)`

**Description:**  
This function is designed to generate form factors for a specified structure or sub-unit within the 'World'. The form factors are weighted by beta factors and normalized by the square of the sum of beta factors. It serves as a user interface to compute these form factors at a given depth and with a specified variable form.

**Parameters:**  
- `myself (structName)`: The name of the structure or sub-unit for which the form factor is to be calculated.
- `depth (int)`: The depth at which the calculation is performed.
- `varForm (int)`: An integer specifying the variable form used in the calculation.

**Return Value:**  
Returns an `ex` (GiNaC expression) object representing the normalized form factor for the specified structure or sub-unit.

**Exceptions:**  
- Throws `SEBException` if the structure or sub-unit name contains invalid characters like colons (:) or periods (.).
- Throws `SEBException` if the specified structure or sub-unit name is unknown in the world.
- Throws `SEBException` for negative depth values.
- Exceptions include additional call stack information for debugging purposes.

**Implementation Details:**  
- Validates the structure or sub-unit name, ensuring it doesn't contain invalid characters and is known in the world.
- Checks for a non-negative depth value.
- Clears any existing data in `betas` and `params` before starting the calculation.
- Calls `GenerateAllToAll` to compute the form factor for the given structure or sub-unit at the specified depth and variable form.
- Normalizes the result by dividing the calculated form factor by the square of the sum of beta factors.
- The function concludes by returning the normalized form factor or throwing an exception in case of errors.

---
---

### `ex World::FormFactor_Unnormalized(string myself, int depth, int varForm)`

**Description:**  
This function is a user interface for generating unnormalized form factors for a specified structure or sub-unit within the 'World'. In this context, the form factors are weighted by beta factors but are not normalized. The function calculates these factors at a given depth and using a specified variable form.

**Parameters:**  
- `myself (string)`: The name of the structure or sub-unit for which the form factor is to be calculated.
- `depth (int)`: The depth at which the calculation is performed.
- `varForm (int)`: An integer specifying the variable form used in the calculation.

**Return Value:**  
Returns an `ex` (GiNaC expression) object representing the unnormalized form factor for the specified structure or sub-unit.

**Exceptions:**  
- Throws `SEBException` if the structure or sub-unit name contains invalid characters like colons (:) or periods (.).
- Throws `SEBException` if the specified structure or sub-unit name is unknown in the world.
- Throws `SEBException` for negative depth values.
- Exceptions include additional call stack information for debugging purposes.

**Implementation Details:**  
- Validates the structure or sub-unit name to ensure it is free from invalid characters and is known in the world.
- Checks for a non-negative depth value.
- Clears any existing data in `betas` and `params` before beginning the calculation.
- Utilizes `GenerateAllToAll` to compute the form factor for the given structure or sub-unit at the specified depth and variable form.
- Unlike the normalized version, this function does not divide the result by the sum of beta factors.
- The function concludes by returning the unnormalized form factor or throwing an exception in case of errors.

---
---

### `ex World::PhaseFactorX(refPoint r1, refPoint r2, int depth)`

**Description:**  
`World::PhaseFactorX` is a function in a C++ context, likely using the GiNaC library for symbolic computation. This function computes the phase factor between two reference points within the same structure, using a specific variable form represented by `XVAR`. Essentially, it's a convenience function that wraps around the `PhaseFactor` method, automatically setting the variable form to `XVAR`, which signifies the use of the variable "x" in the symbolic expressions.

**Parameters:**  
- `r1 (refPoint)`: The first reference point in the structure.
- `r2 (refPoint)`: The second reference point in the structure.
- `depth (int)`: The depth at which the phase factor is to be calculated.

**Return Value:**  
Returns a GiNaC expression (`ex` object) that symbolizes the phase factor calculated between `r1` and `r2` at the specified depth, utilizing "x" as the variable in the calculation.

**Implementation Details:**  
- The function primarily serves as a wrapper for `PhaseFactor`, simplifying its usage by pre-setting the variable form to `XVAR`.
- The use of `XVAR` indicates that in the resulting symbolic expression, "x" is the variable representing specific physical or mathematical quantities, like distance measures, in the computation of the phase factor.
- This function streamlines the process of computing phase factors when "x" is the desired variable, making the interface more user-friendly and specific to certain types of calculations.

---
---

### `ex World::PhaseFactorGeneric(refPoint r1, refPoint r2, int depth)`

**Description:**  
This function is a user interface for generating the phase factor between two reference points, `r1` and `r2`, within the same structure in the 'World'. The function distinguishes itself by using the `GENERIC` representation, where the entire phase factor equation is symbolized as \( \psi \). This representation is particularly useful when the specific details of the phase factor calculation are abstracted or represented generically.

**Parameters:**  
- `r1 (refPoint)`: The first reference point in the structure.
- `r2 (refPoint)`: The second reference point in the structure.
- `depth (int)`: The depth at which the phase factor is to be calculated.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the phase factor between `r1` and `r2`. In this `GENERIC` representation, the phase factor is symbolized by \( \psi \), abstracting the specific computational details.

**Implementation Details:**  
- The function acts as a wrapper for `PhaseFactor`, automatically setting the variable form to `GENERIC`.
- The `GENERIC` form implies a high-level or abstract representation of the phase factor calculation, suitable for contexts where the specifics of the calculation are not as crucial as the conceptual representation.
- By using \( \psi \) to symbolize the phase factor, the function provides a simplified or generalized view of the relationship between the two reference points.
- This approach can be particularly useful for providing an overview or a simplified representation in complex structural analyses where detailed symbolic expressions might be overly complex or unnecessary. Mainly when debugging the use of SEB.

---
---

### `ex World::FormFactorAmplitudeX(refPoint ref, int depth)`

**Description:**  
This function serves as a simplified interface for calculating the form factor amplitude of a specified reference point within the 'World', using a specific variable form denoted by `XVAR`. It acts as a wrapper around the `FormFactorAmplitude` function, automatically setting the variable form to `XVAR`. This setup implies that the function will compute the form factor amplitude with the variable "x" playing a significant role in the GiNaC expression.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the form factor amplitude is to be calculated.
- `depth (int)`: The depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the form factor amplitude for the specified reference point, calculated at the given depth with the variable form set to `XVAR`.

**Implementation Details:**  
- The function utilizes `FormFactorAmplitude`, passing `ref`, `depth`, and `XVAR` as parameters.
- `XVAR` indicates that the symbolic calculations within the GiNaC framework will specifically use "x" as the variable.
- This function provides a convenient and streamlined way to compute form factor amplitudes when "x" is the desired variable in the computation, especially useful in scenarios where the variable "x" has a particular physical or mathematical significance.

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
### `ex World::FormFactorAmplitudeGeneric(refPoint ref, int depth)`

**Implementation Details:**  
- The function leverages `FormFactorAmplitude`, passing the arguments `ref`, `depth`, and `GENERIC` for the variable form.
- The use of `GENERIC` implies that the resulting symbolic expression will not focus on specific variables or detailed mathematical relationships, but rather on a more abstract or generalized representation of the form factor amplitude.
- This function is particularly useful in contexts where the overall concept or pattern of the form factor amplitude is more important than the precise mathematical expression, such as in high-level structural analyses or educational settings where the focus is on conceptual understanding.

---
---

### `ex World::FormFactorAmplitudeX_Unnormalized(refPoint ref, int depth)`

**Description:**  
This function provides a user interface for calculating the unnormalized form factor amplitude for a given reference point within a structure, using a specific variable form represented by `XVAR`. It is a wrapper around the `FormFactorAmplitude_Unnormalized` function, automatically setting the variable form to `XVAR`. This indicates that the calculations within the GiNaC expression will use "x" as the primary variable, and the result will not be normalized.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the unnormalized form factor amplitude is to be calculated.
- `depth (int)`: The depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) that represents the unnormalized form factor amplitude for the specified reference point, computed at the given depth with "x" as the variable in the calculation.

**Implementation Details:**  
- The function utilizes `FormFactorAmplitude_Unnormalized`, passing `ref`, `depth`, and `XVAR` as parameters.
- By using `XVAR`, the function specifies that "x" is the variable in the symbolic expression, adapting the computation to scenarios where "x" represents specific physical or mathematical quantities.
- This version of the function does not normalize the result, making it suitable for applications where unnormalized amplitudes are required or preferred for further calculations or analyses.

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

**Implementation Details:**  
- The function calls `FormFactorAmplitude_Unnormalized`, passing `ref`, `depth`, and `GENERIC` as parameters.
- The use of `GENERIC` as the variable form means that the function provides a high-level or abstract calculation of the form factor amplitude, rather than delving into detailed, variable-specific computations.
- This approach is useful in scenarios where a simplified or generalized understanding of the form factor amplitude is more relevant than a precise, variable-laden symbolic expression. It can be particularly beneficial in educational contexts, overview presentations, or initial stages of structural analysis where the focus is on broad patterns or concepts.

---
---

### `ex World::FormFactorAmplitude_Normalization(refPoint ref, int depth)`

**Description:**  
The `World::FormFactorAmplitude_Normalization` function is designed to compute the normalization factor $\frac{1}{(\beta_1 + \beta_2 + ... + \beta_n)}$ for the form factor amplitude of a specified reference point within a structure. It calculates this using the `BETA` representation, where the form factor amplitude is weighted by beta factors. However, unlike some other form factor amplitude calculations, this result is unnormalized, providing the raw beta-weighted amplitude.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the normalization factor of the form factor amplitude is to be calculated.
- `depth (int)`: The depth at which the normalization factor is to be considered.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the beta-weighted, yet unnormalized, form factor amplitude for the specified reference point. This expression accounts for the specified depth and uses the beta factors as the weighting mechanism.

**Implementation Details:**  
- The function is a specialized use of `FormFactorAmplitude_Unnormalized`, specifically tailored for calculating the normalization factor.
- By setting the variable form to `BETA`, it ensures that the form factor amplitude is computed with beta weighting, which is a common approach in many physical and structural analyses.
- This function is particularly useful in scenarios where the beta-weighted amplitude is required without the normalization step, allowing for further customized manipulation or analysis of the amplitude in subsequent calculations or evaluations.

---
---

### `ex World::FormFactorX(string name, int depth)`

**Description:**  
The `World::FormFactorX` function is tailored to generate form factors for a specified structure or sub-unit, utilizing the `XVAR` representation in its calculations. In this context, `XVAR` indicates that all variables within the equation are substituted with an \( x \), providing a unified and simplified variable representation in the resulting form factor expression.

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the form factor is to be calculated. This identifier is used to select the specific entity within the larger structure for analysis.
- `depth (int)`: Specifies the depth at which the form factor calculation is to be performed. Depth in this context can refer to the level of detail or complexity in the structural analysis.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the form factor for the named structure or sub-unit. In this expression, all variables are represented by \( x \), adhering to the `XVAR` representation method. This standardized variable approach can simplify the expression and make it more manageable for certain types of symbolic or computational analyses.

**Implementation Details:**  
- The function acts as a wrapper around the more general `FormFactor` function, specifying `XVAR` as the variable form.
- By explicitly using `XVAR`, the function ensures that the symbolic calculations and representations within the form factor are uniformly based on the variable \( x \).
- This method is particularly useful in situations where a consistent variable representation is needed, such as in certain types of mathematical modeling, simulations, or when simplifying expressions for educational or presentation purposes.

---
---

### `ex World::FormFactorGeneric(string name, int depth)`

**Description:**  
`World::FormFactorGeneric` is a function designed to calculate form factors for a given structure or sub-unit, using the `GENERIC` representation. In this context, the `GENERIC` representation simplifies the equation by substituting the entire computation with a symbolic representation, denoted by \( F \). This approach is particularly useful for abstracting the complexities of the form factor calculations into a more manageable and conceptual symbol.

**Parameters:**  
- `name (string)`: The identifier of the structure or sub-unit for which the form factor is to be calculated. This name is used to specify the particular entity within the structural model.
- `depth (int)`: Indicates the level of detail or complexity at which the form factor is calculated. The depth parameter helps in fine-tuning the granularity of the analysis.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the form factor for the specified structure or sub-unit. In this expression, the entire equation is symbolized by \( F \), aligning with the `GENERIC` representation. This symbolic representation provides a simplified view of the form factor calculation, focusing on the conceptual aspect rather than the intricate details of the computation.

**Implementation Details:**  
- The function acts as a wrapper around the `FormFactor` method, with `GENERIC` specified as the variable form.
- The use of `GENERIC` ensures that the calculation outputs a generalized symbolic representation, making it suitable for scenarios where a high-level understanding or presentation of the form factor is required.
- This method can be particularly advantageous in educational contexts or in preliminary stages of analysis, where the focus is on understanding the overall behavior or pattern of the form factor rather than delving into specific computational details.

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

### `ex World::FormFactorX_Unnormalized(string name, int depth)`

**Description:**  
`World::FormFactorX_Unnormalized` is a function tailored for computing unnormalized form factors for a specified structure or sub-unit, employing the `XVAR` representation. This representation signifies that all variables within the equation are replaced with \( x \), providing a unified variable approach in the calculation. This function is particularly useful for cases where the form factors are required in an unnormalized state for further analysis or specific computational purposes.

**Parameters:**  
- `name (string)`: Identifies the structure or sub-unit for which the form factor is to be calculated. This name is essential for selecting the appropriate entity within the model or system.
- `depth (int)`: Determines the level of detail or complexity at which the form factor calculation is conducted. Depth plays a crucial role in defining the granularity of the analysis.

**Return Value:**  
Returns a GiNaC expression (`ex` object) that represents the unnormalized form factor for the designated structure or sub-unit. In this expression, all variables are replaced by \( x \), adhering to the `XVAR` representation. This standardized approach simplifies the variable aspect of the form factor calculation, making it more straightforward for certain types of analyses or symbolic manipulations.

**Implementation Details:**  
- The function acts as a wrapper around the `FormFactor_Unnormalized` method, specifying `XVAR` as the variable form.
- By explicitly using `XVAR`, the function ensures that the symbolic computations within the form factor are consistently based on the variable \( x \).
- This method is advantageous in scenarios where a consistent variable representation is desired, particularly in mathematical modeling or simulations where "x" holds specific significance or in situations where simplifying the expression for clarity is beneficial.
---
---
### `ex World::FormFactorGeneric_Unnormalized(string name, int depth)`

**Description:**  
`World::FormFactorGeneric_Unnormalized` is a function tailored to compute unnormalized form factors for a designated structure or sub-unit, employing a `GENERIC` representation. In this context, the `GENERIC` representation simplifies the equation by abstracting the entire computation into a symbolic form, denoted by \( F \). This approach is useful for representing the form factor in a more conceptual and generalized manner, especially beneficial in high-level analyses or educational settings where the focus is on the overarching behavior rather than the detailed computational aspects.

**Parameters:**  
- `name (string)`: The identifier of the structure or sub-unit for which the unnormalized form factor is to be calculated. This name is critical in selecting the specific entity within the structural model.
- `depth (int)`: The level of detail or complexity at which the form factor is calculated. The depth parameter helps in fine-tuning the granularity of the analysis.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the unnormalized form factor for the specified structure or sub-unit. In this expression, the entire computational aspect is symbolized by \( F \), adhering to the `GENERIC` representation. This symbolic representation provides a high-level view of the form factor, focusing on the conceptual aspect rather than the intricate computational details.

**Implementation Details:**  
- The function serves as a wrapper around the `FormFactor_Unnormalized` method, with `GENERIC` specified as the variable form.
- The use of `GENERIC` ensures that the calculation outputs a generalized symbolic representation, making it suitable for scenarios where a high-level understanding or presentation of the form factor is required.
- This method is particularly advantageous in educational contexts or in the preliminary stages of analysis, where the focus is on understanding the overall behavior or pattern of the form factor rather than delving into specific computational details.
---
---

### `ex World::FormFactor_Normalization(string name, int depth)`

**Description:**  
The `World::FormFactor_Normalization` function is designed to calculate the normalization form factors for a specified structure or sub-unit, using the `BETA` representation. This method involves weighting the form factor calculations by beta factors, denoted as \( \beta \). The normalization factor in this context is defined as \( \frac{1}{(\beta_1^2 + \beta_2^2 + ... + \beta_n^2)} \), where \( \beta_i \) are the individual beta factors associated with different components or aspects of the structure or sub-unit.

**Parameters:**  
- `name (string)`: Identifies the structure or sub-unit for which the normalization form factor is to be calculated. This name is crucial for selecting the specific entity within the structural model.
- `depth (int)`: Specifies the level of detail or complexity at which the normalization form factor is considered. The depth parameter plays a key role in defining the granularity of the analysis.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the normalization form factor for the designated structure or sub-unit. This expression is computed with respect to the `BETA` weighting, and the normalization factor is determined as per the formula \( \frac{1}{(\beta_1^2 + \beta_2^2 + ... + \beta_n^2)} \).

**Exceptions:**  
- Raises a `SEBException` in case of any internal errors, such as encountering invalid structure names, negative depth values, or other inconsistencies in the parameters provided. These exceptions ensure the robustness and accuracy of the function by handling potential error scenarios.

**Implementation Details:**  
- The function acts as a wrapper around `FormFactor_Unnormalized`, specifying `BETA` as the variable form. This setup indicates that the computation will utilize beta factors in an unnormalized manner.
- The focus on beta weighting makes this function particularly relevant in analyses where the relative contributions or influences of different components or aspects of the structure or sub-unit are of interest.
- The normalization factor, as defined, provides a means to scale the form factor calculations in a way that accounts for the cumulative impact of all beta factors, making it a vital tool in various analytical and computational scenarios.
---
---
### `ex World::RadiusOfGyration2(string name, int depth)`

**Description:**  
The function `World::RadiusOfGyration2` calculates the radius of gyration squared ($R_g^2$) for a specified structure or sub-unit. This calculation uses the form factor generated using the `GUINIER` representation, which is expanded to extract the coefficients of the power series in terms of the variable `q`. The radius of gyration squared is a key parameter in structural analysis, particularly in the context of polymer physics and molecular biology, as it provides insight into the size and shape of molecules or molecular assemblies.

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the radius of gyration squared is to be calculated.
- `depth (int)`: Specifies the depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the normalized radius of gyration squared ($R_g^2$) for the specified structure or sub-unit.

**Implementation Details:**  
- The function first retrieves the symbol `q` from the `GLEX` (a global lexical singleton for symbolic computation).
- It then calculates the unnormalized form factor `F` using `FormFactor_Unnormalized` with the `GUINIER` representation and expands it as a power series in `q`.
- <span style="color:blue"> In the context of the Guinier approximation, the form factor expansion is given by $F = (\text{sum}_\beta)^2 - q^2 R_g^2/3 + \cdots$, where $R_g^2$ contributions are weighted by beta terms but not normalized.
- The function calculates the radius of gyration squared ($R_g^2$) by dividing the coefficient of $q^2$ by the zeroth coefficient (constant term) and multiplying by -3 to correct the sign and factor. text</span>.
- This approach to calculating $R_g^2$ is particularly useful in scattering studies, where it provides important information about the overall size and distribution of mass within the structure or sub-unit under investigation.
---
---
### `ex World::SMSD_ref2scat(refPoint ref, int depth)`

**Description:**  
The function `World::SMSD_ref2scat` (Sigma Mean Square Distance relative to a scatterer) computes the sigma mean square distance ($\sigma\text{ }MSD$) for a specific reference point within a structure, based on the `GUINIER` representation. This calculation is crucial for understanding the size and internal structure characteristics in scattering studies. It uses the unnormalized form factor amplitude expanded as a power series in terms of the variable `q`.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the sigma mean square distance is to be calculated.
- `depth (int)`: Specifies the depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the sigma mean square distance ($\sigma\text{ }MSD$) for the specified reference point.

**Implementation Details:**  
- The function retrieves the symbol `q` from `GLEX`, a global environment for symbolic computation.
- It calculates the unnormalized form factor amplitude `A` using `FormFactorAmplitude_Unnormalized` with the `GUINIER` representation and expands it as a power series in `q`.
- The expansion of the amplitude `A` in the Guinier approximation is given by $A = (\sum_\beta) - q^2 \langle R^2_{\text{ref}} \rangle \sigma /6 + \cdots$, where $\langle R^2 \rangle$ contributions are weighted by beta terms but not normalized, and $\sigma$ is a scaling factor.
- The sigma mean square distance,  $\sigma\text{ }MSD \), is calculated by dividing the coefficient of $q^2$ by the zeroth coefficient (constant term) and multiplying by -6.
- This calculation of $\sigma\text{ }MSD $ provides insights into the distribution of distances squared (mean square distance) relative to the reference point, scaled by the factor $\sigma$. It is a vital metric in scattering analysis, revealing information about the spatial arrangement and size distribution within the structure or sub-unit at the given reference point.
---
---
### `ex World::SMSD_ref2ref(refPoint r1, refPoint r2, int depth)`

**Description:**  
`World::SMSD_ref2ref` is a function intended for calculating the Sigma Mean Square Distance (SMSD) between two reference points, `r1` and `r2`, within a structure. This computation is particularly useful in scattering analysis, providing insights into the spatial relationships and distances between points within a structure. The function computes the SMSD based on the phase factor between the two reference points, using the `GUINIER` representation and focusing on the second-order term in the series expansion of the phase factor.

**Parameters:**  
- `r1 (refPoint)`: The first reference point in the structure.
- `r2 (refPoint)`: The second reference point in the structure.
- `depth (int)`: Specifies the depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the SMSD between the two reference points. This value is calculated from the coefficient of the $q^2$ term in the series expansion of the phase factor, multiplied by -6 because....

**Implementation Details:**  
- The function begins by retrieving the symbol `q` from `GLEX`, a global lexical environment for symbolic computation.
- It then calculates the phase factor between `r1` and `r2` at the specified depth, using the `GUINIER` representation. This phase factor is expanded as a power series in `q`.
- The SMSD is derived from the coefficient of the $q^2$ term in this expansion. In the context of the Guinier approximation, this coefficient directly relates to the mean square distance between the two reference points.
- By multiplying the coefficient by -6, the function adjusts for the specific mathematical formulation of the mean square distance in the context of scattering analysis.
- This SMSD value is a critical parameter in characterizing the structural and spatial properties of the system under study, especially in understanding how different reference points within the structure are spatially related to each other.
---
---
### `ex World::Count(refPoint ref, int depth)`

**Description:**  
The `World::Count` function is designed to calculate a quantity related to the form factor amplitude for a specified reference point within a structure, using a specific representation denoted as `ONE`. This function utilizes the `FormFactorAmplitude_Unnormalized` method, indicating that the computation is focused on an unnormalized form factor amplitude, but with the simplification that all variables and coefficients are treated as unity (1). This approach can be particularly useful for counting or estimating the number of entities or components associated with the given reference point at a specified depth.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the count or quantity is to be calculated.
- `depth (int)`: Specifies the depth at which the calculation is performed. This parameter controls the level of detail or complexity in the analysis.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the calculated quantity for the specified reference point. The calculation is based on an unnormalized form factor amplitude approach, with all variables and coefficients simplified to one (1).

**Implementation Details:**  
- The function leverages the `FormFactorAmplitude_Unnormalized` method, passing `ref`, `depth`, and `ONE` as parameters.
- The use of `ONE` as the variable form implies a simplified calculation where the detailed numerical aspects of the form factor amplitude are not the focus, and instead, a counting or estimation approach is employed.
- This method can be particularly advantageous in scenarios where a straightforward count or estimate of structural components or entities at a particular reference point is more relevant than a detailed, variable-specific form factor amplitude. Such applications might include basic structural analysis, educational settings, or initial stages of more complex analyses where a general understanding of the quantity or density of components is sought.
---
---
### `ex World::CountPairs(string name, int depth)`

**Description:**  
The function `World::CountPairs` is designed to estimate the number of pairs or interactions within a specified structure or sub-unit, represented by the name parameter. This calculation uses an unnormalized form factor approach with a simplification, denoted by `ONE`, implying that all variables and coefficients in the computation are treated as unity. This method is particularly useful for providing a straightforward count or estimation of pair interactions or relationships at a certain level of detail within the structure.

**Parameters:**  
- `name (string)`: The identifier of the structure or sub-unit for which the pair count is to be calculated. This name is crucial for selecting the specific entity within the overall structure.
- `depth (int)`: Specifies the depth at which the calculation is performed. The depth parameter influences the granularity or level of detail in the estimation of pairs.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the estimated number of pairs or interactions within the specified structure or sub-unit. The calculation is based on an unnormalized form factor approach, where all variables and coefficients are simplified to one (1).

**Implementation Details:**  
- The function utilizes `FormFactor_Unnormalized`, passing `name`, `depth`, and `ONE` as parameters.
- By employing `ONE` as the variable form, the function simplifies the typical form factor amplitude calculation to focus on counting or estimating interactions or pairs, rather than performing a detailed, variable-specific computation.
- This method is particularly advantageous for structural analysis scenarios where a basic understanding of the density or number of interactions within a structure is more relevant than the specific numerical details of the form factor amplitude. Such applications might include preliminary analysis phases, educational purposes, or foundational studies where a general overview of structural interactions is required.
---
---
### `bool World::hasName(string n)`

**Description:**  
The `World::hasName` function is a simple yet essential utility within the `World` class. Its primary purpose is to check if a given name (typically representing a structure, sub-unit, or reference point) exists within the `nameCatalog`, a data structure that maintains a record of names and their corresponding entities in the world.

**Parameters:**  
- `n (string)`: The name to be checked within the `nameCatalog`.

**Return Value:**  
Returns a boolean value:
- `true` if the name `n` exists in the `nameCatalog`.
- `false` if the name `n` is not found in the `nameCatalog`.

**Implementation Details:**  
- The function performs a search in the `nameCatalog` for the provided name `n`.
- It uses the `find` method of the associative container, which efficiently searches for the key `n`.
- The comparison `nameCatalog.find(n) != nameCatalog.end()` checks whether the iterator returned by `find` is not the end iterator of the `nameCatalog`. In associative containers like maps, `find` returns an iterator to the end of the container if the key is not found.
- This function is a crucial part of the `World` class's interface, allowing for quick and efficient checks for the existence of names, which can represent various entities or components within the modeled world. It is especially useful in scenarios where operations depend on the presence or absence of specific named entities in the structure being modeled or analyzed.
---
---
### `bool World::doesSubgraphContainName(int gid, string n)`

**Description:**  
The `World::doesSubgraphContainName` function is designed to determine whether a specified name exists within a particular subgraph of the 'World'. This function is part of a system that likely models complex structures or networks, where each subgraph represents a subset or component of the overall structure.

**Parameters:**  
- `gid (int)`: The identifier of the subgraph in question.
- `n (string)`: The name to be checked within the specified subgraph.

**Return Value:**  
Returns a boolean value:
- `true` if the name `n` is found in the subgraph identified by `gid`.
- `false` if the name `n` is not present in the specified subgraph.

**Exceptions:**  
- Throws `SEBException` if the specified `gid` (graph ID) does not correspond to a valid subgraph within the 'World'. This ensures that the function operates on a valid and existing subgraph.

**Implementation Details:**  
- Initially, the function checks the validity of the provided graph ID `gid` using the `testGraphID` method. This step is crucial to ensure that the operations are performed on an existing subgraph.
- If the graph ID is valid, the function iterates over the elements (identifiers) of the subgraph identified by `gid`, which is accessed from the `subGraphs` data structure.
- The iteration checks each item within the subgraph against the provided name `n`.
- If a match is found (where an item in the subgraph equals `n`), the function returns `true`, indicating that the name exists within the subgraph.
- If no match is found after checking all items, the function returns `false`, indicating that the name is not part of the specified subgraph.
-This function is particularly useful in systems that require validation or verification of the presence of specific entities or components within certain parts (subgraphs) of a larger structure. It is a vital tool for maintaining the integrity and accuracy of operations that depend on the specific arrangement and composition of subgraphs in the modeled world.
---
---
### `bool World::doesStructureContainName(string parent, string sibling)`

**Description:**  
The `World::doesStructureContainName` function is designed to check if a given structure, identified by `parent`, contains a specific entity or component, referred to as `sibling`. This function is integral to systems where structures are composed of various sub-units or smaller structures, and there is a need to verify the composition or arrangement of these components. The function checks only one level down from the parent structure, focusing on its immediate children.

**Parameters:**  
- `parent (string)`: The name of the parent structure in which the presence of the sibling is to be verified.
- `sibling (string)`: The name of the sibling (structure or sub-unit) whose presence within the parent structure is being checked.

**Return Value:**  
Returns a boolean value:
- `true` if the sibling is found within the parent structure.
- `false` if the sibling is not present within the parent structure.

**Exceptions:**  
- Throws `SEBException` if the `parent` does not refer to a valid structure. This ensures that the function is applied to an actual structure within the 'World'.

**Implementation Details:**  
- The function first checks if the provided `parent` name refers to a valid structure using the `isStructure` method. This step is crucial to ensure that the operation is performed on an existing structure.
- If `parent` is a valid structure, the function retrieves the Graph ID (`gid`) of the parent structure using the `getStructure` method, which likely returns an object or data associated with the `parent` structure, including its Graph ID.
- The function then utilizes `doesSubgraphContainName`, passing the retrieved `gid` and the `sibling` name as parameters. This method checks if the sibling is present in the subgraph (or structure) identified by the Graph ID.
- The approach of using `doesSubgraphContainName` allows for leveraging existing functionality to check for the presence of the sibling within the immediate children of the parent structure, thus maintaining efficiency and consistency in the system's operations.
- This function is especially useful in hierarchical or complex structures where understanding the relationship and composition of various components is essential for accurate modeling, analysis, or navigation within the system.
---
---
### `GraphID World::getGraphID(string name)`

**Description:**  
The `World::getGraphID` function is designed to retrieve the Graph ID (`GraphID`) associated with a unique name of a sub-unit or a subgraph within the 'World' structure. This function is crucial for identifying and referencing specific subgraphs or sub-units based on their unique names. It is important to note that the function expects a direct sub-unit or structure name and does not handle compound names like `structure:sub-unit`.

**Parameters:**  
- `name (string)`: The unique name of the sub-unit or structure for which the Graph ID is to be retrieved.

**Return Value:**  
Returns a `GraphID`, which is the identifier associated with the specified name in the 'World' structure.

**Exceptions:**  
- Throws `SEBException` if the specified name contains a colon (`:`). This exception ensures that the name provided is a direct reference to a sub-unit or structure, not a compound or nested name.
- Throws `SEBException` if the specified name is not found in any sub-graph within the 'World'. This ensures that the function operates on valid and existing entities within the system.

**Implementation Details:**  
- The function begins by checking if the provided name contains a colon (`:`), indicating an invalid format for this specific lookup operation.
- It then iterates through the `subGraphs` associative container (likely a map or similar data structure), which holds the relationships between Graph IDs and the names of sub-units or structures.
- For each subgraph, the function iterates through the names associated with it.
- If a match is found (where a name in the subgraph matches the provided `name`), the function returns the Graph ID (`GraphID`) of that subgraph.
- If no match is found after checking all subgraphs, the function raises an exception, indicating that the specified name does not exist within the 'World'.
- This function is integral for navigation and reference within complex structures where entities are identified and accessed based on their unique names. It is particularly useful in systems where accurate identification and linkage of various components are essential for the integrity and functionality of the model or analysis.
---
---
### `GraphID World::getGraphID(SubUnit *s)`

**Description:**  
The `World::getGraphID` function, in this overload, is designed to retrieve the Graph ID (`GraphID`) for a given `SubUnit` object within the 'World' structure. It provides a convenient way to obtain the Graph ID associated with a `SubUnit` by utilizing its name. This method is particularly useful in scenarios where the `SubUnit` object is readily available, and the corresponding Graph ID needs to be identified.

**Parameters:**  
- `s (SubUnit*)`: A pointer to the `SubUnit` object for which the Graph ID is to be retrieved.

**Return Value:**  
Returns a `GraphID`, which is the identifier associated with the `SubUnit` specified by the pointer `s`.

**Implementation Details:**  
- The function begins by calling the `getName` method on the `SubUnit` object pointed to by `s`. This method retrieves the name of the `SubUnit`.
- It then calls the previously defined `getGraphID` function, passing the name of the `SubUnit`. This overloaded version of `getGraphID` performs the lookup based on the name of the sub-unit or structure.
- The `getGraphID` function with the string argument handles the task of searching through the `subGraphs` to find the matching Graph ID for the given name.
- This approach leverages the functionality of the existing `getGraphID` method, ensuring consistency and reducing code duplication. It abstracts away the details of the lookup process, providing a straightforward interface to obtain the Graph ID from a `SubUnit` object.
- This function is a key part of the interface of the `World` class, allowing for efficient and reliable retrieval of Graph IDs based on `SubUnit` objects. It is especially useful in complex structures or systems where navigating and referencing entities based on their object instances is common.
---
---
### `GraphID World::getGraphID(Structure *s)`

**Description:**  
The `World::getGraphID` function, when overloaded for a `Structure` object, is designed to retrieve the Graph ID (`GraphID`) associated with a specific `Structure` within the 'World' structure. Similar to its counterpart for `SubUnit`, this version of the function simplifies the process of obtaining the Graph ID for a `Structure` by using its name. It is particularly useful when a `Structure` object is available, and there's a need to find the corresponding Graph ID in the larger context of the 'World'.

**Parameters:**  
- `s (Structure*)`: A pointer to the `Structure` object for which the Graph ID is to be retrieved.

**Return Value:**  
Returns a `GraphID`, which is the identifier associated with the `Structure` specified by the pointer `s`.

**Implementation Details:**  
- The function calls the `getName` method on the `Structure` object pointed to by `s` to obtain the name of the `Structure`.
- It then utilizes the previously defined `getGraphID` function, passing the name of the `Structure`. This approach ensures that the method for retrieving the Graph ID is consistent regardless of whether the entity is a sub-unit or a structure.
- The string-based `getGraphID` function performs the necessary lookup, searching through the `subGraphs` data structure to find the Graph ID that corresponds to the name of the structure.
- By leveraging the existing `getGraphID` method, this function provides a streamlined and consistent interface for obtaining Graph IDs from `Structure` objects, minimizing code redundancy and maintaining coherence in the class's functionality.
-This function plays an essential role in the `World` class's interface, facilitating easy and accurate access to Graph IDs based on `Structure` objects. It is invaluable in systems where complex structures are modeled, and quick reference to their Graph IDs is frequently required for various operations and analyses.
---
---
### `SubUnit* World::getSubunit(string n)`

**Description:**  
The `World::getSubunit` function is tailored to retrieve a pointer to a `SubUnit` object based on a unique name provided as input. This function is essential within the context of a system that models complex structures composed of various sub-units. It includes validation to ensure the name corresponds to a known sub-unit and verifies that the associated entity is indeed a sub-unit (general) or a child of a sub-unit (sphere, polymer, rod, etc...).

**Parameters:**  
- `n (string)`: The unique name of the sub-unit to be retrieved.

**Return Value:**  
Returns a pointer to the `SubUnit` object associated with the specified name `n`.

**Exceptions:**  
- Throws `SEBException` if the specified name `n` is not found in the `nameCatalog`, ensuring that operations are performed on existing entities.
- Throws `SEBException` if the entity associated with the name `n` is not classified as a sub-unit or a child of a sub-unit, maintaining the integrity of the system's structure.

**Implementation Details:**  
- The function initially checks for the existence of the name `n` within the `nameCatalog` using the `hasName` method. The `nameCatalog` is an associative container mapping names to entity pointers, facilitating the management of the system's various components.
- If the name `n` exists, the function proceeds to obtain the associated entity pointer from the `nameCatalog`. It uses `reinterpret_cast` to convert the generic pointer type to a `SubUnit*` type, aligning with the expected return type.
- The function then verifies the type of the entity pointed to by `sptr` by invoking the `getType` method on the `SubUnit` object. This step ensures that the entity is a sub-unit or a child thereof.
- If the entity's type matches the expected sub-unit classifications, the function returns the `SubUnit` pointer `sptr`. Otherwise, it throws an exception, signaling that the specified name does not correspond to a sub-unit.
- This function is a critical component of the `World` class, enabling access to specific sub-units within the modeled structure. It ensures that further operations or analyses can be accurately and safely performed on validated sub-units, enhancing the system's reliability and robustness.
---
---
### `Structure* World::getStructure(string n)`

**Description:**  
The `World::getStructure` function is designed to retrieve a pointer to a `Structure` object based on a unique name provided as input. This function plays a vital role in systems modeling complex structures, where components are organized hierarchically, and precise access to these components is essential. It includes checks to ensure that the provided name corresponds to a known structure and verifies that the associated entity is indeed a structure.

**Parameters:**  
- `n (string)`: The unique name of the structure to be retrieved.

**Return Value:**  
Returns a pointer to the `Structure` object associated with the specified name `n`.

**Exceptions:**  
- Throws `SEBException` if the specified name `n` is not found within the `nameCatalog`, ensuring that only valid structure names are processed.
- Throws `SEBException` if the entity associated with the name `n` is not a structure, maintaining the integrity of the system's hierarchical organization.

**Implementation Details:**  
- The function first checks for the existence of the name `n` within the `nameCatalog` using the `hasName` method. The `nameCatalog` is likely an associative container mapping names to entity pointers, facilitating the organization and management of the system's components.
- If the name `n` exists, the function proceeds to obtain the associated entity pointer from the `nameCatalog`. It uses `reinterpret_cast` to convert the generic pointer type to a `Structure*` type, aligning with the expected return type.
- The function then verifies the type of the entity pointed to by `sptr` by calling the `getType` method on the `Structure` object. This step ensures that the entity is classified as a structure.
- If the entity's type confirms it is a structure, the function returns the `Structure` pointer `sptr`. Otherwise, it throws an exception, indicating that the specified name does not refer to a structure.
- This function is an integral part of the `World` class, allowing for efficient and type-safe access to structures within the modeled world. It ensures that further operations or analyses can be accurately and safely conducted on validated structures, contributing to the reliability and functionality of the system.
---
---
### `bool World::isSubunit(string n)`

**Description:**  
The `World::isSubunit` function serves as a utility to determine whether a given name corresponds to a sub-unit within the 'World'. This function is essential for distinguishing between different types of entities (such as structures and sub-units) within a complex hierarchical system. It includes a validation step to ensure the name exists within the system and throws an exception if the name is not found.

**Parameters:**  
- `n (string)`: The name to be checked to determine if it represents a sub-unit.

**Return Value:**  
Returns a boolean value:
- `true` if the name `n` corresponds to a sub-unit or a child of a sub-unit.
- `false` otherwise.

**Exceptions:**  
- Throws `SEBException` if the specified name `n` is not found within the `nameCatalog`. This ensures that the function operates on valid entities.

**Implementation Details:**  
- The function first checks for the existence of the name `n` within the `nameCatalog` using the `hasName` method. The `nameCatalog` is an associative container that maps names to pointers of entities, such as sub-units and structures.
- Upon confirming the name's existence, the function retrieves the associated entity pointer from the `nameCatalog`. It does not require casting since the type checking is done through the `getType` method, which is part of a base class or interface (`ABSSubUnit`) implemented by all entities.
- The function then checks the entity's type using the `getType` method. The type is compared against predefined constants `SUBUNIT` and `SUBUNITCHILD`, which represent possible classifications for sub-units within the system.
- If the type matches either `SUBUNIT` or `SUBUNITCHILD`, the function returns `true`, indicating that the name refers to a sub-unit. If not, it returns `false`.
- This function is crucial for operations and analyses that require differentiation between structures and sub-units within the modeled world. It ensures that entities are correctly identified as sub-units before performing sub-unit-specific operations, thereby maintaining the integrity and accuracy of the system's functionality.
---
---
### `bool World::isStructure(string n)`

**Description:**  
The `World::isStructure` function is a utility method within the `World` class, designed to ascertain whether a given name corresponds to a structure in the hierarchical system being modeled. This function plays a critical role in distinguishing between different entity types (such as structures vs. sub-units) and ensures that operations specific to structures are performed on valid structure entities.

**Parameters:**  
- `n (string)`: The name to be checked to determine if it represents a structure within the system.

**Return Value:**  
Returns a boolean value:
- `true` if the name `n` corresponds to a structure.
- `false` otherwise.

**Exceptions:**  
- Throws `SEBException` if the specified name `n` does not exist within the `nameCatalog`, ensuring the function operates on existing entities.

**Implementation Details:**  
- The function initiates by verifying the presence of the name `n` in the `nameCatalog` using the `hasName` method. The `nameCatalog` is an associative container mapping names to pointers of entities, facilitating the management and organization of the system's components.
- Once the existence of the name is confirmed, the function retrieves the associated entity pointer from the `nameCatalog`.
- The retrieved pointer is then used to access the entity's type through the `getType` method. This method is part of the `ABSSubUnit` class or interface, which is likely implemented by all entities in the system, including both structures and sub-units.
- The function compares the entity's type to the predefined constant `STRUCTURE`, representing the classification for structures within the system.
- If the entity's type matches `STRUCTURE`, the function returns `true`, indicating the name refers to a structure. Otherwise, it returns `false`.
- This function is crucial for operations and analyses that necessitate the identification of structures within the modeled world. It ensures the accurate classification of entities as structures, thereby enhancing the reliability and specificity of structure-related operations within the system.
---
---
### `bool World::isLinked(refPoint r1, refPoint r2)`

**Description:**  
The `World::isLinked` function is designed to determine whether two reference points, `r1` and `r2`, are directly linked within the 'World'. This function is essential for understanding the connectivity and relationships between different components or points in the modeled structure. By ensuring reference points are stored and compared in a consistent, sorted order, the function efficiently checks for the existence of a link between the given points.

**Parameters:**  
- `r1 (refPoint)`: The first reference point in the check for linkage.
- `r2 (refPoint)`: The second reference point in the check for linkage.

**Return Value:**  
Returns a boolean value:
- `true` if there is a direct link between `r1` and `r2`.
- `false` otherwise.

**Implementation Details:**  
- The function begins by ensuring that the reference points are in a consistent order, specifically alphabetically sorted. This standardization simplifies the search process by maintaining a predictable order in which links are stored and checked. If `r2` is lexicographically smaller than `r1`, the function swaps their values to maintain this order.
- It then iterates through the `links` container, which holds pairs of linked reference points. Each pair in this container represents a direct link between two points in the 'World'.
- During iteration, the function checks each pair (`link`) to see if it matches the ordered pair (`r1`, `r2`). The comparison is made first against the alphabetically first point (`r1`) and then against the second point (`r2`).
- If a matching pair is found, indicating a direct link between `r1` and `r2`, the function returns `true`.
- If no such pair is found after checking all entries in the `links` container, the function concludes that there is no direct link between `r1` and `r2` and returns `false`.
- This function is a key component of the `World` class, enabling the analysis of connectivity and relationships between points within the modeled structure. It is particularly useful in scenarios where understanding the direct interactions or connections between components is crucial for the analysis or navigation of the structure.
---
---
### `ReferencePointList World::getReferencePoints(refPoint structure)`

**Description:**  
`World::getReferencePoints` is a helper function that retrieves all reference points associated with a specific structure within the 'World'. This function plays a crucial role in mapping out the connectivity and relationships within a structure by gathering all the paths that connect the structure to various reference points. It is particularly useful for understanding the internal configuration and reference points within a given structure.

**Parameters:**  
- `structure (refPoint)`: The reference point identifier for the structure whose reference points are to be retrieved.

**Return Value:**  
Returns a `ReferencePointList`, which is a list of all reference points (paths) associated with the specified structure.

**Implementation Details:**  
- The function initializes an empty `ReferencePointList`, a container to hold the reference points associated with the structure.
- It calls the `addStructureReferences` method, passing the `structure` and the `references` list. This method is responsible for populating the `references` list with all reference points connected to the given structure.
- The `addStructureReferences` method likely iterates over the structure's components, aggregating the reference points or paths that connect to each component.
- After `addStructureReferences` completes its operation, the `references` list contains all the reference points associated with the `structure`.
- The function then returns the populated `ReferencePointList`, providing a comprehensive collection of reference points for the specified structure.
- This function is essential for tasks requiring a detailed understanding of a structure's internal layout and connectivity in the 'World'. It enables users to access and analyze the network of reference points within a structure,
---
## Methods for handling parameters, and evaluating expressions.

---
---
### `ParameterList World::getParams()`

**Description:**  
The `World::getParams` function is designed to provide a copy of the parameter lists maintained within the 'World' class. This function is particularly useful for accessing the combined set of parameters, which includes both `betas` and other parameters represented by `params`. These parameters are crucial for evaluation of output expressions from the system.

**Parameters:**  
- The function does not take any input parameters.

**Return Value:**  
Returns a `ParameterList`, which is a copy of the combined parameter lists (`betas` and `params`) from the 'World'.

**Implementation Details:**  
- The function starts by creating a new `ParameterList` object named `pl`, initializing it with the contents of the `betas` list. The `betas` list contains a set of parameters, related to scatteing lengths within the 'World'.
- It then inserts all the elements from the `params` list into the newly created `pl`. The `params` list likely contains additional parameters that complement or extend the `betas` list.
- The `insert` operation effectively merges the contents of `params` into `pl`, combining the two sets of parameters.
- Finally, the function returns the combined `ParameterList` (`pl`), providing a comprehensive collection of parameters for use in external operations or analyse.
- This function is integral for scenarios where a complete and unified view of the parameters governing the entities in the 'World' is needed. By providing a copy of the combined parameter lists, the function ensures that external operations can utilize these parameters without affecting the original lists, thereby maintaining the integrity of the internal state of the 'World' class.
---
---
### `ParameterList World::getParamsq()`

**Description:**  
The `World::getParamsq` function is tailored to provide a copy of the combined parameter lists from the 'World' class, similar to `getParams`, but with an additional step. This function not only merges the `betas` and `params` lists but also introduces a new parameter `q`, initialized to zero. The addition of `q` is particularly relevant in contexts where `q` (often representing a variable like momentum transfer in scattering problems, known as the 'scattering vector') is a required parameter for subsequent calculations or analyses.

**Parameters:**  
- The function does not take any input parameters.

**Return Value:**  
Returns a `ParameterList`, which is a copy of the combined parameter lists (`betas` and `params`) with an additional parameter `q` set to zero.

**Implementation Details:**  
- The function starts by creating a new `ParameterList` object named `pl`, initializing it with the contents of the `betas` list. The `betas` list contains a set of parameters, relevant to scattering lengths within the 'World'.
- It then inserts all the elements from the `params` list into the `pl`. The `params` list contains additional parameters that comes from the sub units scattering properties or structures generalization of scattering.
- After merging `betas` and `params`, the function retrieves the symbol `q` from `GLEX`, a global environment for symbolic computation. `q` is commonly used in mathematical and physical models.
- The function then adds `q` to the `pl` with a value of 0. This step ensures that `q` is part of the parameter list, initialized to a default value, ready for use in calculations where `q` is required.
- Finally, the function returns the updated `ParameterList` (`pl`), which now includes the combined `betas` and `params` along with the newly added parameter `q`.
- This function is essential in scenarios where a comprehensive parameter list, including a specific variable `q`, is needed for detailed computations or modeling tasks. By providing a unified and ready-to-use set of parameters, `World::getParamsq` facilitates seamless integration of these parameters into various operations and analyses within the system.
---
---
### `ParameterList World::getq(double q)`

**Description:**  
The `World::getq` function is designed to create and return a `ParameterList` that contains the scattering vector `q`, a common variable in scattering theory and related physical analyses. This function initializes the scattering vector with a specific value provided as an argument, making it ready for use in subsequent calculations where the scattering vector is a required parameter.

**Parameters:**  
- `q (double)`: The numerical value to be assigned to the scattering vector `q`.

**Return Value:**  
Returns a `ParameterList`, which contains the scattering vector `q` initialized to the specified value.

**Implementation Details:**  
- The function begins by creating an empty `ParameterList` object named `pl`. This list is intended to hold the scattering vector `q`.
- It then retrieves the symbolic representation of `q` from `GLEX`, which is a singleton for symbolic computation. In physical and mathematical models, `q` often represents a variable such as momentum transfer.
- The scattering vector `q` is then added to the `pl` with the value provided by the function's argument. This is done by assigning the numeric value `q` to the symbolic representation `Q` in the `pl`.
- The function returns the updated `ParameterList` (`pl`), which now includes the scattering vector `q` initialized to the given value.
- This function is particularly useful in scenarios where calculations or analyses require the specific value of the scattering vector `q`. By providing a ready-to-use `ParameterList` with `q` already initialized, `World::getq` simplifies the setup process for these calculations, enhancing the efficiency and accuracy of the modeling or analysis tasks.
---
---
### `ParameterList World::q(double q)`

**Description:**  
The function `World::q` serves as a streamlined interface or alias to the `World::getq` function. It is designed to create and return a `ParameterList` that includes the scattering vector `q`, initialized to a specified value. This function provides a more concise way to access the same functionality as `World::getq`, making the code more readable and easier to use in contexts where the scattering vector `q` is a required parameter.

**Parameters:**  
- `q (double)`: The numerical value to be assigned to the scattering vector `q`.

**Return Value:**  
Returns a `ParameterList`, which includes the scattering vector `q` set to the specified value.

**Implementation Details:**  
- The function directly calls `World::getq`, passing along the provided value of `q`. This delegation maintains consistency in how the scattering vector is handled within the class.
- `World::getq` is responsible for creating a new `ParameterList`, retrieving the symbolic representation of `q` from a global symbolic environment (`GLEX`), and then adding `q` to the `ParameterList` with the specified numerical value.
- The resulting `ParameterList`, returned by `World::getq`, is then returned by the `World::q` function.
- This approach of having a shorter-named function (`q`) that wraps around a more descriptively named function (`getq`) is particularly beneficial for enhancing code readability and ease of use, especially in scenarios where the scattering vector `q` is frequently initialized and used across different parts of the system. It simplifies the interface for users of the `World` class, allowing them to quickly and efficiently set up the required `ParameterList` for their calculations or analyses.
---
---
### `double World::setParameter(ParameterList& pl, string str, double x)`

**Description:**  
The function `World::setParameter` is designed to update a given `ParameterList` (`pl`) by setting a new value for a specified parameter. It is a versatile function for modifying or initializing parameters within a `ParameterList`, which is used for evaluating various equations within the 'World'. 

**Parameters:**  
- `pl (ParameterList&)`: A reference to the `ParameterList` where the parameter is to be set or updated.
- `str (string)`: The name of the parameter to get in symbol library and then set in the `ParameterList`.
- `x (double)`: The numerical value to be assigned to the specified parameter.

**Return Value:**  
Returns the numerical value `x` that has been set for the parameter.

**Implementation Details:**  
- The function begins by retrieving the symbolic representation of the parameter named `str` from `GLEX`, a global environment for symbolic computation. This step translates the string name of the parameter into a symbolic expression (`ex`) that can be used in the `ParameterList`.
- It then sets or updates the value of this parameter in the provided `ParameterList` (`pl`) to the specified numerical value `x`. This is done by assigning `x` to the symbolic expression `e` in `pl`.
- The function returns the value `x` that has been set, providing a confirmation of the operation's success.
- This function is an essential tool for dynamically managing the parameters in the `World` class, allowing users to easily modify or set up the necessary parameters for their specific tasks or models. The ability to update parameters on-the-fly enhances the flexibility and adaptability of the system to various computational needs.
---
---
### `DoubleVector World::linspace(double q1, double q2, int n)`

**Description:**  
The function `World::linspace` is designed to generate a linearly spaced vector of double precision floating-point numbers. This vector spans the range from `q1` to `q2` and includes `n` equally spaced points. This function is akin to the `linspace` function found in numerical computing environments and is particularly useful for creating a series of points for simulations, analyses, or graphical plots.

**Parameters:**  
- `q1 (double)`: The starting value of the range.
- `q2 (double)`: The ending value of the range.
- `n (int)`: The number of points to be generated in the range.

**Return Value:**  
Returns a `DoubleVector`, which is a vector containing `n` linearly spaced values ranging from `q1` to `q2`.

**Exceptions:**  
- Throws `SEBException` if either `q1` or `q2` is less than or equal to 0, ensuring that the range values are positive.
- Throws `SEBException` if `n` is less than or equal to 1, requiring that at least two points are specified to create a meaningful range.

**Implementation Details:**  
- The function first ensures that `q1` is less than or equal to `q2`. If not, it swaps `q1` and `q2` to maintain a consistent range direction.
- It then checks the validity of the input values: `q1` and `q2` must be positive, and `n` must be greater than 1. These checks ensure that the function operates on a valid range and generates a meaningful series of points.
- A `DoubleVector` named `q` is initialized to store the linearly spaced points.
- The function calculates each point in the range using the formula `((q2 - q1) * i / (n - 1)) + q1`, where `i` is the current index, iterating from 0 to `n-1`.
- Each calculated point is added to the `q` vector.
- Once all points are calculated, the `q` vector is returned.
- This function is essential in scenarios where a set of evenly spaced numeric points is required, such as in data sampling, numerical simulations, or creating plots and graphs. The ability to dynamically generate these points based on specified range and count parameters adds significant flexibility and utility to the `World` class.
---
---
### `DoubleVector World::logspace(double q1, double q2, int n)`

**Description:**  
The `World::logspace` function is designed to generate a vector of double precision floating-point numbers that are logarithmically spaced between `q1` and `q2`. This is particularly useful for scenarios where a logarithmic scale is more appropriate than a linear scale, such as in frequency domain analyses or when dealing with data that spans several orders of magnitude.

**Parameters:**  
- `q1 (double)`: The starting value of the logarithmic range.
- `q2 (double)`: The ending value of the logarithmic range.
- `n (int)`: The number of points to be generated in the range.

**Return Value:**  
Returns a `DoubleVector`, which is a vector containing `n` logarithmically spaced values ranging from `q1` to `q2`.

**Exceptions:**  
- Throws `SEBException` if either `q1` or `q2` is less than or equal to 0, ensuring that the range values are positive and suitable for logarithmic spacing.
- Throws `SEBException` if `n` is less than or equal to 1, requiring at least two points to create a meaningful range.

**Implementation Details:**  
- The function first ensures that `q1` is less than or equal to `q2`. If not, it swaps `q1` and `q2` to maintain a consistent range direction.
- It checks the validity of the input values: `q1` and `q2` must be positive for logarithmic calculations, and `n` must be greater than 1 to generate a valid range.
- A `DoubleVector` named `q` is initialized to store the logarithmically spaced points.
- The function calculates each point in the range using the formula `pow(10.0, log10(q2/q1) * i / (n-1) + log10(q1))`, where `i` is the current index, iterating from 0 to `n-1`. This formula generates logarithmically spaced values.
- Each calculated point is added to the `q` vector.
- Once all points are calculated, the `q` vector is returned.
- This function is essential in situations where data or phenomena exhibit exponential or multiplicative patterns, making logarithmic spacing more relevant than linear spacing. It is widely used in various scientific and engineering fields for tasks like frequency response analysis, spectrum analysis, and other logarithmic scale applications.
---
---
### `DoubleVector World::logspace(double q1, double q2, double base)`

**Description:**  
The `World::logspace` function, in this variation, generates a vector of double precision floating-point numbers that are spaced along a logarithmic scale defined by a specified base. This function is particularly useful in scenarios where data or phenomena are best represented on a logarithmic scale, and the user needs to specify a custom base for the logarithmic progression.

**Parameters:**  
- `q1 (double)`: The starting value of the logarithmic range.
- `q2 (double)`: The ending value of the logarithmic range.
- `base (double)`: The base of the logarithmic scale used to generate the points.

**Return Value:**  
Returns a `DoubleVector`, a vector containing values that are logarithmically spaced between `q1` and `q2` using the specified base.

**Exceptions:**  
- Throws `SEBException` if either `q1` or `q2` is less than or equal to 0, as logarithmic calculations require positive range values.
- Throws `SEBException` if the specified base is less than or equal to 1, as the logarithmic scale requires a base greater than one.

**Implementation Details:**  
- The function first ensures that `q1` is less than or equal to `q2`. If not, it swaps `q1` and `q2` to maintain a consistent range direction.
- It checks the validity of the input values: `q1` and `q2` must be positive, and the base must be greater than one for meaningful logarithmic calculations.
- A `DoubleVector` named `q` is initialized to store the logarithmically spaced points.
- The function iteratively calculates points, starting from `q1` and repeatedly multiplying by the base, until the value exceeds `q2`. This loop generates values that are logarithmically spaced according to the specified base.
- Each calculated point within the range is added to the `q` vector.
- Once the loop completes, the `q` vector, containing the logarithmically spaced values, is returned.
- This function is essential for generating data points on a customizable logarithmic scale, particularly in fields like signal processing, acoustic analysis, and other scientific areas where exponential or multiplicative patterns are prevalent. The ability to specify the base provides additional flexibility for modeling and analysis according to specific requirements or characteristics of the data or phenomena being studied.
---
---
### `double World::Evaluate(ex e, ParameterList& pl)`

**Description:**  
The function `World::Evaluate` is designed to evaluate a mathematical expression represented by a GiNaC `ex` object, given a set of parameters contained within a `ParameterList`. This function plays a crucial role in numerical computations, where symbolic expressions need to be evaluated to produce numeric results based on specific parameter values.

**Parameters:**  
- `e (ex)`: A GiNaC expression object representing the mathematical expression to be evaluated.
- `pl (ParameterList&)`: A reference to a `ParameterList` containing the parameters required for evaluating the expression.

**Return Value:**  
Returns the numeric result of evaluating the expression `e` with the given parameters `pl`.

**Exceptions:**  
- Throws `SEBException` if the expression `e` does not evaluate to a numeric value. This exception is raised if not all necessary parameters were specified in `pl`, or if the expression inherently does not yield a numeric result.

**Implementation Details:**  
- The function begins by substituting the parameters from `pl` into the expression `e`. This is accomplished using the `subs` method, which replaces the symbolic variables in `e` with their corresponding numeric values from `pl`.
- After substitution, the `evalf` method is called on the resulting expression to perform the numeric evaluation.
- Before returning the result, the function checks whether the evaluated expression is of type `numeric` using `is_a<numeric>`. This check ensures that the expression indeed evaluates to a numeric value, making it safe to convert and return as a `double`.
- If the check is successful, the function converts the `numeric` result to a `double` using `ex_to<numeric>(result).to_double()` and returns this value.
- In cases where the result is not a `numeric` type, indicating that the expression did not evaluate to a numeric value (possibly due to missing parameters or other issues), the function throws an `SEBException`.
- The `World::Evaluate` function is essential for performing numerical evaluations of symbolic expressions within the `World` system. It enables the conversion of complex symbolic formulas into concrete numeric results based on specific parameter values, facilitating accurate and practical computations in various applications.
---
---
### `double World::Evaluate(ex e, ParameterList& pl, double q)`

**Description:**  
The `World::Evaluate` function is an extension of the basic `Evaluate` method, designed to evaluate a mathematical expression (`ex` object) with an additional parameter `q`. This version is particularly useful in scenarios where the expression `e` depends on a specific value of `q`, such as in scattering theory or other physical models where `q` often represents a momentum transfer vector or a similar parameter.

**Parameters:**  
- `e (ex)`: A GiNaC expression object representing the mathematical expression to be evaluated.
- `pl (ParameterList&)`: A reference to a `ParameterList` containing the initial set of parameters required for evaluating the expression.
- `q (double)`: A numeric value for the additional parameter `q` to be used in the evaluation.

**Return Value:**  
Returns the numeric result of evaluating the expression `e` with the given parameters `pl` and the additional parameter `q`.

**Exceptions:**  
- Throws `SEBException` if the expression `e` does not evaluate to a numeric value. This exception could be raised if the expression requires parameters that are not provided in `pl`, or if `e` inherently does not yield a numeric result.

**Implementation Details:**  
- The function begins by substituting the parameters from `pl` into the expression `e`.
- It then additionally substitutes the value of `q` into the expression. This is done by calling `getq(q)`, which returns a `ParameterList` with the scattering vector `q` set to the specified value, and then performing a further substitution.
- After both substitutions, `evalf` is used to evaluate the expression numerically.
- Before returning the result, the function checks whether the evaluated expression is of type `numeric` using `is_a<numeric>`. This step ensures that the result can be safely converted to a `double`.
- If the result is a numeric type, it is converted to a `double` and returned. Otherwise, an `SEBException` is thrown.
- This function significantly enhances the flexibility and applicability of the `World` class by allowing for dynamic evaluations of expressions with varying parameters, particularly the common and important parameter `q`. It enables users to perform detailed and specific numerical analyses based on symbolic expressions.
---
---
### `DoubleVector World::Evaluate(ex e, ParameterList& pl, DoubleVector& q)`

**Description:**  
The `World::Evaluate` function in this version is designed to evaluate a mathematical expression (`ex` object) for multiple values of a parameter `q`, used in scenarios involving a range of values. It computes the expression for each value in a `DoubleVector` of `q` values, returning the results in a corresponding `DoubleVector`.

**Parameters:**  
- `e (ex)`: A GiNaC expression object representing the mathematical expression to be evaluated.
- `pl (ParameterList&)`: A reference to a `ParameterList` containing the parameters required for evaluating the expression, excluding the variable `q`.
- `q (DoubleVector&)`: A vector of double precision floating-point numbers representing different values of the parameter `q` for which the expression `e` is to be evaluated.

**Return Value:**  
Returns a `DoubleVector` (vector of doubles), with each element corresponding to the result of evaluating the expression `e` for the respective value of `q` in the input `DoubleVector`.

**Exceptions:**  
- Throws `SEBException` if the expression `e` does not evaluate to a numeric value for any `q` value. This could occur if the expression requires parameters that are not provided in `pl`, or if the expression inherently does not yield a numeric result.

**Implementation Details:**  
- The function initializes a `DoubleVector` named `I` with the same size as the input `q` vector, to store the results of the evaluations.
- It substitutes the parameters from `pl` into the expression `e`, preparing it for further substitution with different `q` values.
- The function then iterates over each value in the `q` vector. For each iteration:
  - The value of `q` from the vector is substituted into the expression using `getq(q[i])`, which returns a `ParameterList` with `q` set to the current value.
  - The expression is numerically evaluated with the current `q` value using `evalf`.
  - If the result is a numeric type, it is converted to a `double` and stored in the corresponding index of the `I` vector.
  - If the result is not numeric, an `SEBException` is thrown.
- After iterating through all values of `q`, the function returns the `I` vector containing the evaluation results.
- This version of `World::Evaluate` is essential for performing batch evaluations of an expression over a range of parameter values.
---
---
### `DoubleVector World::Evaluate(ex e, ParameterList& pl, DoubleVector& q, string fname, string comment, string prefix)`

**Description:**  
The `World::Evaluate` function in this version is designed not only to evaluate a mathematical expression (`ex` object) for multiple values of a parameter `q`, but also to output the results along with relevant information to a specified file. It performs the evaluation across a range of `q` values, generates an output file with details about the evaluation, and includes comments and parameters for documentation purposes.

**Parameters:**  
- `e (ex)`: A GiNaC expression object representing the mathematical expression to be evaluated.
- `pl (ParameterList&)`: A reference to a `ParameterList` containing the parameters required for evaluating the expression, excluding the variable `q`.
- `q (DoubleVector&)`: A vector of double precision floating-point numbers representing different values of the parameter `q` for which the expression `e` is to be evaluated.
- `fname (string)`: The name of the file where the results and information are to be saved.
- `comment (string)`: A comment or description to be included in the output file.
- `prefix (string)`: A string prefix to be added before each line in the output file for formatting or comment purposes.

**Return Value:**  
Returns a `DoubleVector` containing the results of evaluating the expression `e` for each value of `q`.

**Exceptions:**  
- Throws `SEBException` if there is an issue opening the specified file `fname`. This ensures that the results are only processed if they can be successfully saved to the file.

**Implementation Details:**  
- The function first evaluates the expression `e` for each value in the `q` vector using the existing `Evaluate` method. The results are stored in a `DoubleVector` named `I`.
- It then attempts to open an output file stream (`ofstream`) with the provided file name `fname`.
- If the file cannot be opened, the function throws an `SEBException`.
- Once the file is successfully opened, the function writes the prefixed header, comment, and expression details to the file.
- It iterates through the `ParameterList` `pl`, writing each parameter and its value to the file, prefixed as specified.
- The function then iterates through the `q` and `I` vectors, writing each `q` value and its corresponding evaluation result to the file.
- After all data has been written, the file is closed.
- The `I` vector is returned, containing the evaluation results.
- This function is particularly useful for scenarios where documentation of the evaluation process, including the expression, parameters, and results, is required. It not only performs the numerical evaluations but also provides a comprehensive record of the process and results, which can be used for analysis, reporting, or further processing.
---
---
### `void World::folderprint(string name, string StructureString, bool isLast)`

**Description:**  
`World::folderprint` is a function designed to visually represent the hierarchical structure of nested structures and sub-units in the 'World' in a format similar to a directory or folder tree. It provides a clear and organized way to display the relationships and nesting of structures and sub-units, enhancing understanding and navigation of the complex structure within the 'World'.

**Parameters:**  
- `name (string)`: The name of the current structure or sub-unit to be printed.
- `StructureString (string)`: A string representing the indentation and tree structure, used for formatting the output to show the hierarchy.
- `isLast (bool)`: A boolean flag indicating whether the current item is the last in its level of the hierarchy, affecting the tree branch style in the output.

**Implementation Details:**  
- The function checks whether the name provided refers to a structure or a sub-unit using the `isStructure` and `isSubunit` methods.
- If `name` refers to a structure:
  - It prints the current `StructureString` followed by a tree branch symbol (`└──` for the last item or `├──` otherwise) and the structure name.
  - It retrieves the Graph ID (`gid`) of the structure and iterates over its subgraph, calling `folderprint` recursively for each nested item (structure or sub-unit) within the subgraph. The `StructureString` is updated for indentation, and `isLast` is determined based on the position in the iteration.
- If `name` refers to a sub-unit:
  - It prints the current `StructureString` followed by the appropriate tree branch symbol and the sub-unit name.
- If the name does not refer to either a structure or a sub-unit, it throws an `SEBException`, indicating an unexpected scenario.
- The recursion and iteration effectively traverse the entire hierarchy of structures and sub-units, printing each in a visually organized tree format.

**Usage and Applications:**  
This function is particularly useful for visualizing the organization and relationships of structures and sub-units within complex systems. The folder-like print format makes it easier to understand the hierarchical layout, akin to viewing a file system's directory structure. It can be used for debugging, documentation, or providing a clear overview of the structural organization in the 'World'.

---
---
### `void World::printGraphIDs()`

**Description:**  
`World::printGraphIDs` is a function developed to display the association between sub-units or structures and their corresponding sub-graphs within the 'World'. This function iterates through each sub-graph and prints out its Graph ID along with the names of all sub-units or structures belonging to it. Additionally, if an item is a structure, it also prints the Graph ID of that structure, providing a clear and comprehensive mapping of the items to their respective sub-graphs.

**Implementation Details:**  
- The function iterates over the `subGraphs` container, which is likely a map or an associative array where each entry consists of a Graph ID (key) and a list of names (values) corresponding to sub-units or structures.
- For each entry (`g`) in `subGraphs`:
  - The function prints the Graph ID (`g.first`), followed by an arrow (`->`), indicating the mapping from the Graph ID to the list of names.
  - It then iterates through the list of names (`g.second`), each representing a sub-unit or structure within that particular sub-graph.
  - For each name (`n`) in the list:
    - The name is printed.
    - If the name corresponds to a structure (checked using `isStructure`), the function additionally prints the Graph ID of that structure. This is retrieved using `getStructure(n)->getGraphID()`.
    - The names are separated by spaces for clarity.
- The function prints each sub-graph's content on a new line, providing a clear and organized output of the mappings.

**Usage and Applications:**  
This function is particularly useful for gaining insights into the structure and organization of the 'World', especially in understanding how various sub-units and structures are grouped into sub-graphs. It can serve as a valuable tool for debugging, verifying the correctness of the structure setup, and for documentation purposes. By visualizing the relationships between sub-units, structures, and their respective sub-graphs, users can effectively navigate and comprehend the complex hierarchical organization within the 'World'.

---
---
### `void World::printPath(ReferencePointList path, string prefix, string postfix)`

**Description:**  
`World::printPath` is a function designed to print out the elements of a `ReferencePointList`, typically representing a path or a sequence of reference points within the 'World'. Each reference point in the path is printed with a specified prefix and postfix, allowing for a customizable and clear presentation of the path.

**Parameters:**  
- `path (ReferencePointList)`: A list of reference points representing a path within the 'World'.
- `prefix (string)`: A string to be printed before each reference point. This is useful for formatting or providing context.
- `postfix (string)`: A string to be printed after each reference point. This can be used for formatting, adding separators, or providing additional context.

**Implementation Details:**  
- The function iterates over each reference point (`p`) in the given `ReferencePointList` (`path`).
- For each reference point, the function prints the `prefix`, followed by the reference point `p`, and then the `postfix`.
- The loop ensures that each reference point in the list is printed with the specified formatting.
- The function does not return any value as its primary purpose is to output information to the console or standard output.

**Usage and Applications:**  
This function is particularly useful for visualizing paths or sequences of reference points in a clear and formatted manner. The ability to specify custom prefixes and postfixes allows for flexibility in how the path is presented, making it suitable for various applications such as debugging, data presentation, or logging. It provides a straightforward way to convey the sequence and structure of paths within the complex organization of the 'World', enhancing understanding and communication of the spatial relationships and connectivity within the system.

---
---
### `void World::printLinks()`

**Description:**  
`World::printLinks` is a function dedicated to displaying all the links present in the 'World'. Each link connects two reference points, indicating a relationship or connection between them. This function iterates through all the links and prints them in a visually structured format, enhancing the understanding of the connectivity within the 'World'.

**Implementation Details:**  
- The function iterates over the `links` container. This container is likely a collection of pairs, where each pair (`it`) represents a link between two reference points.
- For each link in the `links` container:
  - The function sets the width of the output to 50 characters. This fixed width formatting ensures that the output is uniformly aligned for better readability.
  - It then prints the first reference point of the link (`it.first`), aligns the output to the right, and follows it with a visual representation of a link (`<--->`). This symbolizes the connection between the two reference points.
  - Finally, the second reference point of the link (`it.second`) is printed.
  - Each link is printed on a new line, providing a clear and organized view of all the links.

**Usage and Applications:**  
This function is particularly useful for visualizing the network of connections or relationships between various reference points in the 'World'. It provides a comprehensive overview of how different elements within the 'World' are interlinked, which can be crucial for understanding the structure's overall organization, for debugging purposes, or for documentation. By presenting the links in a consistent and structured format, the function facilitates easy interpretation and analysis of the connectivity within the system.

---
---
### `void World::printList(ReferencePointList path, string prefix, string postfix)`

**Description:**  
The function `World::printList` is designed to print the elements of a `ReferencePointList`, such as a path or sequence of reference points, with customizable formatting. It iterates through the `ReferencePointList`, printing each reference point with a specified prefix and postfix, where the postfix is applied to all but the last element in the list. This function is particularly useful for displaying sequences of reference points in a structured and readable format.

**Parameters:**  
- `path (ReferencePointList)`: A list of reference points representing a sequence or path within the 'World'.
- `prefix (string)`: A string to be printed before each reference point. Useful for adding context or formatting to the output.
- `postfix (string)`: A string to be printed after each reference point, except for the last one in the list. This can be used for adding separators or additional context.

**Implementation Details:**  
- The function iterates through the `ReferencePointList` using a for-loop. It uses iterators (`it`) to traverse the list from the beginning to the end.
- For each reference point in the list:
  - The function prints the `prefix`, followed by the current reference point (`*it`).
  - If the current reference point is not the last element in the list (`path.back()`), the function also prints the `postfix`. This ensures that the postfix is not applied after the final element, maintaining a clean output format.
- The loop continues until all elements in the `ReferencePointList` have been processed and printed.

**Usage and Applications:**  
`World::printList` is useful for visualizing sequences or paths of reference points, especially in complex systems where understanding the order and relationships between points is essential. The ability to customize the output with prefixes and postfixes allows for flexible formatting, making the function suitable for various applications such as reporting, debugging, or data presentation. The decision to exclude the postfix after the last element ensures a more polished and logical output format.

---
---
### `string to_string_cform(ex e)`

**Description:**  
The function `to_string_cform` is designed to convert a GiNaC expression (`ex` object) into a string representation formatted in C-style syntax. This function is particularly useful for scenarios where GiNaC expressions need to be exported or presented in a format compatible with C or C++ source code. By leveraging GiNaC's `csrc_double` printer, the function ensures the output string is ready for direct inclusion in C/C++ projects, facilitating seamless integration of symbolic computations into numerical codebases.

**Parameters:**  
- `e (ex)`: The GiNaC expression to be converted into C-style string format.

**Return Value:**  
Returns a `string` containing the C-style formatted representation of the GiNaC expression.

**Implementation Details:**  
- The function initializes an output string stream (`ostringstream oss`), which serves as a temporary container for the formatted string.
- It sets the output format of the stream to `csrc_double` using the `<<` operator. The `csrc_double` flag instructs GiNaC to format the expression in a way that is compatible with C/C++ double precision floating-point syntax.
- The GiNaC expression `e` is then streamed into `oss` using the `<<` operator, converting it into the specified C-style format.
- The function uses `oss.str()` to extract the formatted string from the output stream and stores it in a temporary string variable `tmp`.
- Finally, the function returns `tmp`, containing the C-style formatted representation of the expression.

**Usage and Applications:**  
`to_string_cform` is essential for developers and researchers who work with symbolic expressions in GiNaC and need to integrate these expressions into C or C++ numerical simulations, analyses, or other codebases. The ability to automatically convert complex symbolic expressions into C-compatible code snippets saves time and reduces the potential for errors in manually translating mathematical formulas. This function enables a smooth workflow between symbolic computation environments and numerical programming, enhancing productivity and ensuring accuracy in the implementation of mathematical models.

---
---
### `string to_string_python(ex e)`

**Description:**  
The function `to_string_python` is crafted to convert a GiNaC expression (`ex` object) into a string representation that is formatted according to Python syntax. This function facilitates the integration of symbolic computations performed in C++ using GiNaC into Python scripts or applications, allowing for seamless transition of mathematical expressions between different programming environments.

**Parameters:**  
- `e (ex)`: The GiNaC expression to be converted into Python-style string format.

**Return Value:**  
Returns a `string` containing the Python-formatted representation of the GiNaC expression.

**Implementation Details:**  
- The function initializes an output string stream (`ostringstream oss`), which acts as a temporary holder for the formatted string.
- It utilizes the `python` printer of GiNaC, applied through the `<<` operator to the output stream, specifying that the expression `e` should be formatted according to Python syntax.
- The GiNaC expression `e` is streamed into `oss`, converting it into the desired Python-style format.
- After conversion, the formatted string is extracted from `oss` using the `oss.str()` method and stored in a temporary string variable `tmp`.
- The function concludes by returning `tmp`, which now contains the Python-style formatted representation of the expression.

**Usage and Applications:**  
`to_string_python` is highly beneficial for scenarios where symbolic expressions generated or manipulated in C++ need to be used within Python environments, such as for further analysis, visualization, or integration into larger Python-based computational workflows. This function bridges the gap between C++ and Python, enabling researchers, scientists, and developers to leverage the strengths of both languages—GiNaC's powerful symbolic computation capabilities within C++ and Python's extensive ecosystem for data analysis and scientific computing.

---
---
### `string to_string_latex(ex e)`

**Description:**  
The function `to_string_latex` is designed to convert a GiNaC expression (`ex` object) into a string representation formatted in LaTeX syntax. This function enables the seamless integration of mathematical expressions into documents, presentations, or any material that supports LaTeX, facilitating high-quality presentation of symbolic mathematics.

**Parameters:**  
- `e (ex)`: The GiNaC expression to be converted into LaTeX-style string format.

**Return Value:**  
Returns a `string` containing the LaTeX-formatted representation of the GiNaC expression.

**Implementation Details:**  
- The function initializes an output string stream (`ostringstream oss`), which acts as a temporary container for the formatted string.
- It utilizes the `latex` flag with the `<<` operator on the output stream, specifying that the expression `e` should be formatted according to LaTeX syntax. This ensures that the expression is converted into a format that is readily usable in LaTeX documents for typesetting mathematical content.
- The GiNaC expression `e` is streamed into `oss`, converting it into the LaTeX format.
- After the conversion, the formatted string is extracted from `oss` using the `oss.str()` method and stored in a temporary string variable `tmp`.
- The function concludes by returning `tmp`, which contains the LaTeX-formatted representation of the expression.

**Usage and Applications:**  
`to_string_latex` is invaluable for researchers, educators, and anyone involved in the production of scientific or mathematical documentation. It allows for the easy incorporation of complex symbolic expressions into LaTeX documents, ensuring accurate and visually appealing presentation of mathematical content. This function bridges the gap between symbolic computation in GiNaC and the typesetting capabilities of LaTeX, enhancing productivity and ensuring that the mathematical integrity of expressions is maintained when moving from computation to documentation.

---
---
### `string to_string(ex e)`

**Description:**  
The function `to_string` converts a GiNaC expression (`ex` object) into its standard string representation. This function is designed to provide a straightforward way to obtain a textual representation of symbolic expressions managed by the GiNaC library, making it easier to display, log, or process these expressions in text-based formats.

**Parameters:**  
- `e (ex)`: The GiNaC expression that needs to be converted into a string.

**Return Value:**  
Returns a `string` that contains the textual representation of the GiNaC expression `e`.

**Implementation Details:**  
- An output string stream (`ostringstream oss`) is initialized to serve as a temporary buffer for the formatted string.
- The GiNaC expression `e` is streamed into `oss` using the `<<` operator. This operation leverages GiNaC's default printing mechanism to generate a textual representation of the expression.
- After streaming the expression into the output stream, `oss.str()` is called to convert the contents of `oss` into a standard `string`. This resulting string (`tmp`) contains the expression `e` in its textual form.
- The function returns `tmp`, providing the caller with the string representation of the expression.

**Usage and Applications:**  
`to_string` is a versatile function that can be used in various contexts where symbolic expressions need to be represented as text. It is particularly useful for debugging purposes, logging expression evaluations, or any scenario where expressions need to be presented in a human-readable format. The function simplifies the process of converting complex symbolic expressions into strings, making it easier to work with these expressions outside the symbolic computation environment.

## Examples
For pratical examples of using SEB see [Examples on using SEB](https://github.com/Tobionecenobi/SEB/wiki/Examples-on-usages-of-SEB)