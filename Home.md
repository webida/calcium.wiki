# Welcome to the calcium wiki!

Calcium is a code analysis engine for JavaScript content assist. 
- It generates and solves inclusion-based constraints on types.
- It provides several functions that look into the analysis results.
- Those query results can be used to provide some content assist in editors.

## Analysis
### Language support
Currently, calcium can analyze programs written in ES5.
It additionally supports some ES6 features including block scope, arrow function, rest parameter, destructuring, default values.

### Abstraction
Calcium abstracts data to their types. 
- abstract all numbers into number type ( similar for other primitive data )
- null and undefined are ignored.
- abstract all of the objects from one constructor into one object type
- abstract all of the function instances at one location into one function type if they have the same abstract scope.

### Constraints
On each of statements and expressions, we generate constraints and types are propagated according to the constraints. 
We do not present the details of constraint generation. However, you can the overview from the data structure we use in the analysis. 

## Data structures
We use the several data structures for the analysis.
Since the data structures reflect the design of the analysis domain, it is crucial to understand the analysis.

### Type
`Type` is the super-class of all types. It has several sub-classes.
- `ObjType` extends `Type`: `ObjType` is the class for abstract objects. Each `FnType` has one `ObjType` instance which represents all of its concrete objects. `ObjType` has instance variable `props` which is a mapping from string properties to `AVal`s. We use `null` value to represent the unknown properties. 
- `PrimType` extends `Type` : `PrimType` has 3 instances - `PrimNumber`, `PrimString` and `PrimBoolean`. We abstract each primitive value into one of the 3 instances. 
- `FnType` extends `ObjType` : Since functions are also objects, `FnType` inherits `ObjType`. `FnType` has additional information specific for functions like list of parameters, abstract scope, lexical this and so on.
- `ArrType` extends `ObjType` : `ArrType` is the class for arrays. 

### AVal
Calcium basically collects possible types of expressions and variables into corresponding sets. 
`AVal`s basically constitute not only type sets but also propagation graph.
- `AVal`'s instance variable `types` collects its types. 
- `AVal`'s instance variable `forwards` collects its propagation targets. Here, a propagation target can be either `AVal` or `CSTR`.

Therefore, we know the propagation status from `types` and propagation graphs from `forwards`.
`AVal`'s two most important methods are : 
- `addType(type)` : add a single type to `this` and also add `type` to each target in `forwards`.
- `propagate(target)` : add all the types it has to the `target` and adds `target` to its `forwards`.

### VarBlock

### Scope

### Context

### Status

### AbsCache
For each analysis, we use only one instance `AbsCache` which is `Ĉ`.
`Ĉ` is basically a mapping from program location and context to its corresponding `AVal`. 
It is useful when querying the analysis result since `Ĉ` has most of the data. 

### CSTR
CSTR is the super class of special constraints.
A CSTR instance can be a target for type propagation since it has addType function.
However, the behavior of addType is quite different from that of AbsVal. 
- ReadProp
- WriteProp
- IsAdded
- IsCallee
- IsCtor
- IfObjType

## Calcium plugin for webida
### Assist features
- Rename variables
- Select same variables
- Highlight same variables
- Highlight same this keywords
- Jump to function definition
- Highlight escaping statements
- Auto-completion
- Show type information
- Show argument hints

### Requests and responses to calcium

## Future Plan
