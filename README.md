# Containers-SmallOrderedSet

[![CI](https://github.com/pharo-containers/Containers-SmallOrderedSet/actions/workflows/CI.yml/badge.svg)](https://github.com/pharo-containers/Containers-SmallOrderedSet/actions/workflows/CI.yml)
![Pharo](https://img.shields.io/badge/Pharo-13%20%7C%2014%20%7C%2015-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A simple implementation 

This package is part of the Containers project: This project is to collect, clean, 
test and document alternate collection datastructures. Each package is modular so that users 
can only load the collection they need without 100 of related collections.

## Loading

```smalltalk
Metacello new
  baseline: 'ContainersSmallOrderedSet';
  repository: 'github://pharo-containers/Containers-SmallOrderedSet:v1.0.0/';
  load.
```

## If you want to depend on it

```smalltalk
  spec 
    baseline: 'ContainersSmallOrderedSet' 
    with: [ spec repository: 'github://pharo-containers/Containers-SmallOrderedSet:v1.0.0/' ].
  ```

----
The best way to predict the future is to do it!
Less talking more doing. stephane.ducasse@inria.fr
