# H₂O Potential Energy Scan

## Overview

This script automates a potential energy scan of an H₂O molecule using CP2K.

The script systematically changes an O–H bond distance in a CP2K input file, generates multiple input files, runs CP2K energy calculations, extracts the calculated energies, and plots the resulting potential energy curve.

The script was developed as part of my CP2K practice to learn how Python can be used to automate repetitive computational chemistry calculations.

## Input

The script starts from the following CP2K input file:

```text
H2O_POTENTIAL.inp
