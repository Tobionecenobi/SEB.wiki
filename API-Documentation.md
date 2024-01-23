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
The function `World::RadiusOfGyration2` calculates the radius of gyration squared (\( R_g^2 \)) for a specified structure or sub-unit. This calculation uses the form factor generated using the `GUINIER` representation, which is expanded to extract the coefficients of the power series in terms of the variable `q`. The radius of gyration squared is a key parameter in structural analysis, particularly in the context of polymer physics and molecular biology, as it provides insight into the size and shape of molecules or molecular assemblies.

**Parameters:**  
- `name (string)`: The name of the structure or sub-unit for which the radius of gyration squared is to be calculated.
- `depth (int)`: Specifies the depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the normalized radius of gyration squared (\( R_g^2 \)) for the specified structure or sub-unit.

**Implementation Details:**  
- The function first retrieves the symbol `q` from the `GLEX` (presumably a global lexical environment for symbolic computation).
- It then calculates the unnormalized form factor `F` using `FormFactor_Unnormalized` with the `GUINIER` representation and expands it as a power series in `q`.
- <span style="color:blue"> In the context of the Guinier approximation, the form factor expansion is given by \( F = (\text{sum}_\beta)^2 - q^2 R_g^2/3 + \cdots \), where \( R_g^2 \) contributions are weighted by beta terms but not normalized.
- The function calculates the radius of gyration squared (\( R_g^2 \)) by dividing the coefficient of \( q^2 \) by the zeroth coefficient (constant term) and multiplying by -3 to correct the sign and factor. text</span>.
- This approach to calculating \( R_g^2 \) is particularly useful in scattering studies, where it provides important information about the overall size and distribution of mass within the structure or sub-unit under investigation.
---
---
### `ex World::SMSD_ref2scat(refPoint ref, int depth)`

**Description:**  
The function `World::SMSD_ref2scat` (Sigma Mean Square Distance relative to a scatterer) computes the sigma mean square distance (\( \sigma_{MSD} \)) for a specific reference point within a structure, based on the `GUINIER` representation. This calculation is crucial for understanding the size and internal structure characteristics in scattering studies. It uses the unnormalized form factor amplitude expanded as a power series in terms of the variable `q`.

**Parameters:**  
- `ref (refPoint)`: The reference point for which the sigma mean square distance is to be calculated.
- `depth (int)`: Specifies the depth at which the calculation is performed.

**Return Value:**  
Returns a GiNaC expression (`ex` object) representing the sigma mean square distance (\( \sigma_{MSD} \)) for the specified reference point.

**Implementation Details:**  
- The function retrieves the symbol `q` from `GLEX`, a global environment for symbolic computation.
- It calculates the unnormalized form factor amplitude `A` using `FormFactorAmplitude_Unnormalized` with the `GUINIER` representation and expands it as a power series in `q`.
- The expansion of the amplitude `A` in the Guinier approximation is given by \( A = (\sum_\beta) - q^2 \langle R^2_{\text{ref}} \rangle \sigma /6 + \cdots \), where \( \langle R^2 \rangle \) contributions are weighted by beta terms but not normalized, and \( \sigma \) is a scaling factor.
- The sigma mean square distance, \( \sigma_{MSD} \), is calculated by dividing the coefficient of \( q^2 \) by the zeroth coefficient (constant term) and multiplying by -6.
- This calculation of \( MSD \) provides insights into the distribution of distances squared (mean square distance) relative to the reference point, scaled by the factor \( \sigma \). It is a vital metric in scattering analysis, revealing information about the spatial arrangement and size distribution within the structure or sub-unit at the given reference point.
---
---

---
---

---
---

---
---


## Examples
Practical use cases or snippets to showcase how to use functions or classes.