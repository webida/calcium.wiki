# Welcome to the calcium wiki!

Calcium is a code analysis engine for JavaScript content assist. 
- It generates and solves inclusion-based constraints on types.
- It provides several functions that look into the analysis results.
- Those query results can be used to provide some content assist in editors.

## Overview
Calcium 

## Data structures
### Types
### AbsVal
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

## Requests and responses

## Calcium plugin for webida