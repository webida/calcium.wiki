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

## Data structures
We use the following data structures for the analysis. 

### Type
`Type` is the super-class of all types. It has several sub-classes.
- `ObjType` extends `Type`
- `PrimType` extends `Type`
- `FnType` extends `ObjType`
- `ArrType` extends `ObjType`

### AVal
Calcium basically collects possible types of expressions and variables into corresponding sets. 
`AVal`s basically constitute type sets and propagation graph.
- `AVal`'s instance variable `types` collects the propagated types. 
- `AVal`'s additional instance variable `forwards` collects its propagation targets. Here, a propagation target can be either `AVal` or `CSTR`.
Therefore, we know the propagation status from `AVal`'s `types` and propagation graphs from `AVal`'s `forwards`.
`AVal`'s two most important methods are : 
- `addType(type)` : it adds a single type to the `AVal`. It also adds the `type` to `forwards` targets.
- `propagate(target)` : it adds all the type it has to the `target` and adds the `target` to `forwards`.

### VarBlock

### Scope

### Context

### Status

### Cache
Cache is a mapping from program location and context to its corresponding AbsVal. 
It is useful when querying the analysis result since the Cache has most of the result. 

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
