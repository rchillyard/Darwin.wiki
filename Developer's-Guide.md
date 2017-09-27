# Developer's Guide

## General Mechanism and Types

_Darwin_ is a general purpose framework for performing evolutionary computation (via so-called genetic algorithms). The types defined in the framework are as generic as possible, thus allowing the
programmer to extend these types for their own purposes. Generally speaking, these types which may be extended are in the form of traits.

Nevertheless, in contrast to the extensibility of the types, there is a certain structure which is normally followed to
* ensure that evolution proceeds as expected.
* This basic structure follows the natural world as much as is reasonably possible.
* Of course, if you don't want this full structure, you aren't obliged to utilize all of it.

The full progression begins with a _Sequence[B]_, consisting of a _Seq_ of bases, each of parametric type _B_ (defined by the extender).
A _Sequence_ is transcribed into _Genotype[G,P]_ via a _Transcriber[B,G]_.
A _Genome[B,G,P]_ governs this transcription by specifying the various required types and methods.
_Genomic[B,G,P]_ refers to the type which is a function: _Nucleus[B]_=>_Genotype[G,P]_
where _Nucleus_ is a collection of _Sequences_.

A _Genotype_ is made up of a _Seq_ of _Gene[G,P]_ where _P_ and _G_ are parametric types which relate to ploidy and genetics, respectively.
A _Genotype_ is expressed as a _Phenotype[T]_ via an _Expresser[G,P,T]_.
A _Phenome[G,P,T]_ governs this expression by specifying the various required types and methods.
_Phenomic[G,P,T]_ refers to the type which is a function: _Genotype[G,P]_=>_Phenotype[T]_.

A _Phenotype_ is made up of a _Seq_ of _Trait[T]_ where _T_ is a parametric type related to observable characteristics (traits).
A _Phenotype_ is adapted to an _Adaptatype[X]_ via an _Adapter[T,X]_.
An _Ecology[T,X]_ governs this adaption by specifying the various required types and methods.
_Ecological[T,X]_ refers to the type which is a function: _Phenotype[T]_=>_Adaptatype[X]_.

An _Adaptatype_ consists of a _Seq_ of _Adaptation[X]_ where _X_ is a parametric type related to fitness of a trait in an environment.

TODO describe the mechanism for calculating fitness from an _Adaptatype/Environment_

Type _B_ is formally known as _BaseType_;
Type _G_ is formally known as _GeneType_;
Type _P_ is formally known as _Ploidy_;
Type _T_ is formally known as _TraitType_;
Type _X_ is formally known as _EcoType_.

There are additional parametric types: 
Type _V_ is the version type (used to define a "generation");
