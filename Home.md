##Introduction

This package is a library of UI components:

* to display FeatureTable objects in appropriate table 
* to display SequenceInfo objects in appropriate viewer
* to display DNA/RNA/Protein Sequence objects in several viewers: text, graphic, HCA (protein only), etc.
* to display BLAST results in a dedicated viewer

In other words, this library is the appropriate friend of the [Bioinformatics Core library](https://github.com/pgdurand/Bioinformatics-Core-API).

##Simple Use cases

You can review some use cases of this library by looking at the [src/example](https://github.com/pgdurand/Bioinformatics-UI-API/tree/master/src/example) source codes. You will see how to setup a Cartographic Sequence Viewer, a Sequence Viewer, a Blast Viewer, etc. More on this in the [README.md](https://github.com/pgdurand/Bioinformatics-UI-API/blob/master/README.md) file of this project.

##Extended Use cases

You can also review the following software source codes that make an extensive use of this UI library:

* [BLAST Filter](https://github.com/pgdurand/BLAST-Filter-Tool): relies on the Filter UI components
* [BioDocumentViewer](https://github.com/pgdurand/BioDocumentViewer): relies on the Sequence UI components
* [BlastViewer](https://github.com/pgdurand/BlastViewer): relies on the Blast UI components

Moreover, all these softwares use the [Java Generic Application Framework (jGAF)](https://github.com/pgdurand/jGAF) library enabling to easily setup multi-OS UI-based applications.

##Documentation

Javadoc is [here](https://pgdurand.github.io/Bioinformatics-UI-API/api/).
