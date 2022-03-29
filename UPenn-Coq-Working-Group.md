
Here live the materials for the 2022 UPenn Coq Working Group.

## Meetings

### March 24, 2022 

* Topic: Equations and Locally Nameless
* Leader: Stephanie
* Location/Time: Levine 307, 12-2pm, also on Zoom

##### Material

* https://github.com/sweirich/equations-ln/
* Coq v8.15

##### Information & Homework

>  Original locally nameless representation tutorial: https://github.com/DeepSpec/dsss17/tree/master/Stlc

### March 31, 2022

* Topic: Coinduction Library
* Leader: Yannick
* Location/Time: Levine 307, 12-2pm, also on Zoom


##### Material

* https://github.com/damien-pous/coinduction


##### Information & Installation Instructions

> The purpose of this session is to discover the `coinduction` library, written by Damien Pous.
> My plan is to go with everyone through basic notions of coinduction and proofs by coinduction in lattices on paper, and to see how it can be mirrored in Coq using the library.
> We will then discuss something called up-to techniques, and once again study what they look like using the library.

> We will study, depending on time and interest, streams and/or CCS as examples. We’ll use files with holes to be filled live, so please be ready to prove things :)
> But of course no need to stick to the plan, feel free to derail it and ask questions/offer comments during the session!

> The library is based on the paper `Coinduction All the Way Up` by Damien Pous (https://hal.archives-ouvertes.fr/hal-01259622).

> Most of the material we will use has been initially written by Damien as well, and can be found on github (https://github.com/damien-pous/coinduction-examples)! We will use modified versions of these files containing exercices to fill in.

> Installation pre-requisites:
> - `opam install coq-coinduction`
> Support for 8.15 is not yet released on opam. If you want it, then:
> `git clone git@github.com:damien-pous/coinduction.git`
> `cd coinduction`
> `git checkout v8.15`
> `cd ..`
> `opam pin coinduction`
> - If we cover ccs, then additional useful dependencies:
> `opam install coq-aac-tactics`
> `opam install coq-relation-algebra`

> Homework:
> If you have never studied anything related to bisimulation or coinduction, it would be great if you find the time to just read the chapter 1 (p11 to p27) of Davide Sangiorgi’s book `Introduction to Bisimulation and Coinduction` (pm me if you need a pdf version of it).