# Goals

The goals of Darwin include:

* providing the most flexible framework possible to enable application developers to implement what they really need, rather than having to make compromises because the framework doesn't fit their use case;
* providing a platform for the ultimate in speed: because this is a moving target, Darwin is as agnostic as it is possible to be regarding the actual compute platform on which it should run;
* providing an educational tool to demonstrate, with the best possible visualizations, the mechanisms of a genetic algorithm (again, Darwin tries to be agnostic regarding the visualization capability);
* providing an architecture which enables the simplest means of developing an application: by providing a plugin container for such apps.

# Architecture

The architecture of Darwin is based on the idea of a plugin container. Pluggable components include the following:

* applications;
* visualizers;
* an evolver (basically, a clock which sends out messages at customizable time intervals);
* compute engines.