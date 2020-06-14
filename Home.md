Tools for distance-based phylogenetic trees.<br>
Programs include general data analysis tools.

The software is designed for UNIX, written in C++ and `bash` scripts.<br>
Running an executable without parameters prints a short instruction.<br>
Running a C++ executable with the parameter `-help` prints an instruction on parameters.

An _object_ is something (gene, genome) that evolves making up an evolution tree.<br>
The interior nodes if this tree are extinct objects, whereas the leaves of this tree are extant objects.<br>
The _dissimilarity_ between two objects is the length of the path between the two tree nodes plus a random noise.<br>
A _distance tree_ of a set of objects is an estimation of their evolution tree where each object is a leaf and the distances between tree leaves approximate the dissimilarities between the objects.

Each object should have a _name_ - a sequence of alpha-numeric characters or '_' symbols.<br>
A _list of objects_ file is a file where each line is an object name.