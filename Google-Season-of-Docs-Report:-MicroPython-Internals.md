# Introduction

MicroPython is an alternate implementation of the Python programming language. It is aimed to be mostly compatible with Python 3.4 but has a subset of some of the functionality, especially data types and modules. MicroPython is lean and efficient to run on microcontrollers and resource-constrained environments [1]. The project is open source and has attracted many users and contributors over time. Documenting the project will foster more growth in users but also contributors of new features. Contributing to MicroPython usually involves working on either the core run time, porting to a new board/operating system, or maintaining a new library. This Google season of docs project focused on the documentation of the internals of the MicroPython project. The major themes being the inner workings of the interpreter itself, porting the language to a new platform, and creating a new module.

# Project Overview

The project adds MicroPython internals documentation to the already established [](docs.micropython.org). From community feedback, one of the mentors, Jim Mussared advised we move this documentation under a “develop” section. The goal is to cover  MicroPython details from the perspective of a developer, working on the implementation of MicroPython itself. This will lead to a gentle contribution curve for anyone looking to get involved in the project.

# Technical Writer Applications and Community Bonding

During the GSOD application period, I shared the following [documentation outline](https://github.com/micropython/micropython/pull/6098) that was reviewed by the community.

* 1\. Introduction
    * 1.1\. MicroPython Vs CPython
    * 1.2\. Getting Started 
    * 1.3\. Folder Structure
* 2\. The MicroPython Core Runtime
    * 2.1\. The Grammar
    * 2.2\. The Lexer
    * 2.3\. The Parser
    * 2.4\. The Compiler
    * 2.5\. Memory Management
    * 2.6\. Optimizations
    * 2.7\. Support for C Modules
    * 2.8\. Writing Tests
    * 2.9\. Adding a Core Module
    * 2.10\. The Public API
    * 2.11\. The Dynamically Loaded Modules
    * 2.12\. What really Happens when you run a MicroPython Program
* 3\. Implementing a MicroPython Library
    * 3.1\. The Source files Structure
    * 3.2\. Compiling for a Port
    * 3.3\. MicroPython Library Management
* 4\. Porting MicroPython to a new Platform
    * 4.1\. Getting Started
    * 4.2\. Pin Mapping
    * 4.3\. AF Mapping
    * 4.4\. The Pin Module

During the community bonding period, I took tome to understand the project and refine this outline.

# Doc Development

During document development,

![alt text][[Documenting MicroPython Internals] 

[Documenting MicroPython Internals]: https://github.com/nanjekyejoannah/micropython/blob/master/gsodproj.PNG "Documenting MicroPython Internals"






1. https://github.com/micropython/micropython

