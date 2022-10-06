Welcome to the AlgebraicQuantumChemistry wiki!

# AlgebraicQuantumChemistry
## Research of quantum chemistry through computational algebra
## Language: Python with sympy, numpy, and other libraries. 
## Aim: 
### Computation of analitycal formulas of molecular integrals with GTO (Gaussian-Type Orbitals)
### Study of electronic structures of molecule from the viewpoint of algebraic variety

In this project,  we study the first-principles approach of quantum chemistry through symbolic computation.

In [KIKUCHI2013], Akihito Kikuchi presented an example of the first-principles approach of quantum chemistry, wherein a contemporary technique of computational algebraic geometry is adopted. The author of that article prepared the analytic energy functional of one hydrogen molecule. He approximated it by a polynomial, and, through symbolic differentiation, he composed a set of polynomial equations which gives the minima of the energy functional.  Finally, he was successful in solving it using the Gr\"obner basis technique. To construct one- or two-electron integrals, he used the Slater-Type Orbitals (STO) for atomic orbitals.

However, the STO  is not the standard way of today's quantum chemistry, for it is an unsettled problem how to construct analytical representations of two-electron integrals in poly-atomic systems using STO.  Currently, as an alternative, most researchers use Gaussian-Type-Orbitals (GTO) because of the easiness of GTO in symbolic manipulation.

For this reason, we choose GTO as the basic ingredient of the research. We prepare the electron integrals using GTO, and according to the fundamental scheme of [KIKUCHI2013], we derive the polynomial equations to unravel the quantum states. We solve them through computational algebra packages, such as Singular, using symbolic-numeric computations.

In this repository, we put our computer programs which enable us to pursue the following targets.

(1) The analytical computation of atomic-orbital integrals by GTO

(2) The algebraic method to solve polynomial equations by the Groebner basis technique

(3) EXAMPLES of Unrestricted Hartree-Fock (UHF) or Restricted Hartree-Fock (RHF) computations.


The progrmams are written in Python, with the intensive usage of sympy library.


[KIKUCHI2013] 
@article{KIKUCHI2013, 
title="An approach to first principles electronic structure computation by symbolic-numeric computation", 
author="Kikuchi,Akihito", 
journal="QScience Connect",
volume="2013:14",year=2013, note=" http://dx.doi.org/10.5339/connect.2013.14 "}

We also make use of the technique of computer algebra expounded by following resources.

@book{kikuchiquantum2021,
  title={Quantum Mechanics built on Algebraic Geometry: Emerging Physics through Symbolic Computation},
  author={Kikuchi, Akihito},
  year={2021},
  publisher={Eliva Press}
}

@article{kikuchigalois,
  title={Galois and Class Field Theory for Quantum Chemists},
  author={Kikuchi, Ichio and Kikuchi, Akihito},
  publisher={OSF Preprints},journal={OSF Preprints},
  year={2020},
  note={\url{ https://osf.io/preprints/n46rf/ }}
}

@article{kikuchi2019computational,
  title={Computational Algebraic Geometry and Quantum Mechanics: An Initiative toward Post Contemporary Quantum Chemistry},
  author={Kikuchi, Akihito and Kikuchi, Ichio},
  journal={Journal of Multidisciplinary Research and Reviews},
  volume={1},
  pages={47--79},
  year={2019},
  publisher={Innovationinfo},
  note={\url{ https://www.innovationinfo.org/journal-of-multidisciplinary-research-and-reviews } \url{ DOI: 10.3619/JMRR.1000118 }}
}

@book{kikuchi2018computer,
  title={Computer Algebra and Materials Physics: A Practical Guidebook to Group Theoretical Computations in Materials Science},
  author={Kikuchi, Akihito},
  volume={272},
  year={2018},
  publisher={Springer}
}


