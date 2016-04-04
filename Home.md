#LeoTask

LeoTask is a parallel task running and results aggregation (MapReduce) framework. It is a free and open-source project designed to facilitate running computational intensive tasks [1]. The framework implements the MapReduce model, allocating tasks to multi-cores of a computer and aggregating results according to a XML based configuration file. The framework includes mechanisms to automatically recover applications from interruptions caused by accidents (e.g. Power Cut). Applications using the framework can continue running after an interruption without losing its calculated results.

[**Download**](../blob/master/leotask/demo/leotask.zip?raw=true) | [**Introduction**](../blob/master/leotask/doc/introduction.pdf?raw=true) | [**Applications**](https://github.com/mleoking/LeoTaskApp) | [**Discussion**](http://groups.google.com/forum/#!forum/leotask)

## Features:

* Automatic & parallel parameter space exploration.
* Flexible & configuration-based result aggregation.
* Programming model focusing only on the key logic.
* Reliable & automatic interruption recovery.
* Ultra lightweight ~ 300KB Jar.

## Utilities:
* [All dynamic & cloneable networks structures](../blob/master/leotask/src/app/org/leores/demo/NetDemo.java): a node, a link, a network, a network set (within which networks can overlap with each other), multiplex networks.
* [Integration with Gnuplot](../blob/master/leotask/src/app/org/leores/demo/JGnuplotDemo.java): hybrid programming with Gnuplot, output statistic results as Gnuplot scripts.
* [Network generation according to common network models](../blob/master/leotask/src/app/org/leores/demo/ModDemo.java): random networks, scale-free networks, etc.
* [DelimitedReader](../blob/master/leotask/src/app/org/leores/demo/DelimitedReaderDemo.java): a sophisticated reader that explores CSV (Comma-Separated Values) files like a database.
* [Fast random number generator based on the Mersenne Twister algorithm](../blob/master/leotask/src/app/org/leores/demo/RandomUtilDemo.java).
* [Versatile curve fitter and function value optimizer (minimizer)](../blob/master/leotask/src/app/org/leores/demo/MathDemo.java).