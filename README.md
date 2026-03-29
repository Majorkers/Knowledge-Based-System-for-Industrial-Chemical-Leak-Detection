# Knowledge-Based-System-for-Industrial-Chemical-Leak-Detection
# Project Report: Chemical Pollution Detection System

## Problem Description
This repository contains the implementation of a knowledge-based system developed to address a chemical leak scenario in a manufacturing plant. The purpose of the system is twofold: first, to identify the chemical substance that leaked into an adjacent river, and second, to pinpoint the exact source of the leak, namely the specific warehouse from which the pollution originated.

The resolution process relies on data collected from a monitoring station. The station provides reliable measurements regarding the substance's pH, solubility, specific gravity, color, smell, radioactivity, and spectroscopic findings. The system analyzes these measurements, compares them against the known properties of the stored chemicals (acids, bases, oils), and isolates the culprit. 

Subsequently, a reverse search is executed through the drainage network. The system guides the user by asking targeted questions about the contamination status of specific manholes, aiming to eliminate paths and deduce the source warehouse with the minimum possible number of questions.

## Development Environment and Architecture
The modeling of the static knowledge was carried out using the Protégé software, version 3.x. The selection of this specific generation of the tool is critical, as Protégé 3.x supports knowledge representation using frames. This approach is directly compatible with the object-oriented extension of the CLIPS language (COOL), allowing for the seamless transfer of data structures.

The generated Protégé files that structure the project are the following:
First, the ClassOntology.pont file acts as the schema of the knowledge base, containing the definitions of the classes (such as Chemical, Store, Manhole) and their properties (slots). 
Second, the Instances.pins file hosts the ontology instances, meaning the actual data of the chemical substances, the spatial arrangement of the warehouses, and the topology of the manhole network. 
Third, the TheProject.pprj file forms the core of the project for the Protégé graphical user interface, linking the ontology with the instances.
Finally, the LogFiles.pjrn file maintains the history of changes made during the development phase.

## Execution Instructions for the End User
To execute the project on a local system, the user must follow a specific sequence of steps to interface the static knowledge of Protégé with the dynamic inference engine of CLIPS.

1. It is required to download and install Protégé 3.5 (or a similar version from the 3.x series). Newer versions like 4.x or 5.x do not support the frame-based file format used here.
2. The user must download all the files of this repository into the same local directory to preserve the relative paths between the files.
3. By double-clicking the TheProject.pprj file, Protégé will load the ontology. Through the graphical interface, the user can navigate the classes and instances, or add new data if they wish to scale the problem.
4. For the execution of the logic, the CLIPS environment is required. The user must export the project from Protégé into a CLIPS format, a process that will automatically generate the corresponding code files containing the defclass and definstances commands.
5. In the CLIPS command line, the user first loads the generated static knowledge files and then the rules file (which encodes the dynamic knowledge and the search strategy).
6. Using the reset command, the inference engine is initialized, and with the run command, the execution of the program begins. The system will then start interacting with the user by requesting the monitoring station measurements.

The system is designed to be fully extensible. The user can modify the instances file in Protégé, adding new chemicals or a more complex drainage network, without requiring any changes to the general resolution rules written in CLIPS.
