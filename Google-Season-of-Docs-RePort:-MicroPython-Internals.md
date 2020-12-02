# Introduction

MicroPython is an alternate implementation of the Python programming language. It is aimed to be mostly compatible with Python 3.4 but has a subset of some of the functionality, especially data types and modules. MicroPython is lean and efficient to run on microcontrollers and resource-constrained environments [1]. The project is open source and has attracted many users and contributors over time. Documenting the project will foster more growth in users but also contributors of new features. Contributing to MicroPython usually involves working on either the core run time, porting to a new board/operating system, or maintaining a new library. This Google season of docs project focused on the documentation of the internals of the MicroPython project. The major themes being the inner workings of the interpreter itself, porting the language to a new platform, and creating a new module.

# Project Overview

The project adds MicroPython internals documentation to the already established [](docs.micropython.org). From community feedback, one of the mentors, Jim Mussared advised we move this documentation under a “develop” section. The goal is to cover  MicroPython details from the perspective of a developer, working on the implementation of MicroPython itself. This will lead to a gentle contribution curve for anyone looking to get involved in the project.

# Project Details

During the GSOD application period, I shared the following [documentation outline](https://github.com/micropython/micropython/pull/6098) that was reviewed by the community.

1. Introduction
- MicroPython Vs CPython
- Getting and Building the Code
* Clone the source code
* Build the source code
Running the tests
Folder Structure
The MicroPython Core Runtime
The Grammar
The Lexer
The Parser
The Compiler
Emitting Bytecode
Emitting Native Code
Type Checking
Memory Management
Optimizations
String Interning
Open Addressing
Linear Probing
Support for C Modules
Writing Tests
Adding a Core Module
The Public API
The Dynamically Loaded Modules
What really Happens when you run a MicroPython Program
Implementing a MicroPython Library
The Source files Structure
Compiling the Module
Compiling for a Port
MicroPython Library Management
Porting MicroPython to a new Platform
Getting Started
The Minimum Port
Pin Mapping
AF Mapping
The Pin Module




1. https://github.com/micropython/micropython

