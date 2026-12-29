# MSTM_f2py

Python interface (via [f2py](https://numpy.org/doc/stable/f2py/)) for **MSTM**
(Multiple Sphere T-Matrix), the Fortran code by Daniel W. Mackowski for computing
the scattering of electromagnetic waves by collections of spheres.

## References

- D. W. Mackowski & M. I. Mishchenko, "A multiple sphere T-matrix Fortran code for
  use on parallel computer clusters", J. Quant. Spectrosc. Radiat. Transfer 112,
  2182-2192 (2011)
- M. I. Mishchenko, L. D. Travis & D. W. Mackowski, "T-matrix codes for the
  computation of electromagnetic scattering by nonspherical and aggregated particles"

## Status

Work in progress. The Fortran sources will be added in a later commit.

## Requirements (planned)

- Python >= 3.10
- NumPy
- A Fortran compiler (gfortran) with f2py support
