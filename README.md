# Project 3


## Instructions

In this project, you will solve a two-dimensional, two-phase flow (i.e. oil and water) reservoir simulation in a heterogeneous reservoir with multiple wells.  Essentially, all of the functionality needed to do this was already implemented in [Homework Assignment 20](https://github.com/PGE323M/assignment20).  We will use real data from the Nechelik reservoir that we have looked at several times throughout the semester.

For this project, you should implement `Project3` in `project3.py` which inherits from `TwoPhaseFlow` (which inherits from `TwoDimReservoir` and `BuckleyLeverett`).

You will need to implement some functionality to read the porosity and permeability information from a file as you did in [Project2](https://github.com/PGE323M/project2).  You will notice in [inputs.yml](inputs.yml), that these values take the filenames [`Nechelik_perm.dat`](Nechelik_perm.dat) and [`Nechelik_poro.dat`](Nechelik_poro.dat).  These files have the permeability and porosity data, respectively, for each grid block. (You probably have already updated your [Homework Assignment 17](https://github.com/PGE323M/assignment17) files to include this functionality and not need to do this again.)

Use your [Project 1](https://github.com/PGE323M/project1) work to check the supplied `Nechelik_depth.dat`, which records reservoir depths in the same grid ordering as the property files.

Other than reading the data from a file, you may not need to write any additional code for your simulation to work.  However, it might be a good idea to write a few plotting routines to produce some plots like this one

![img](images/contour.png)

to help you determine if your code is working correctly.

As you know, the actual Nechelik field has an irregular geometry as shown in the figure, with maximum $d = 100$ ft, $h = 5753$ ft and maximum $L = 7060.5$ ft. There are $N = 1188$ values in the data files corresponding to $N_x$ = 54 and $N_y$ = 22 grids to be used in the reservoir.  The reservoir has constant properties $\mu_w = \mu_o = 1$ cp, $B_w = B_o = 1$, $c_o = 1 \times 10^{-5}$ psi⁻¹ and $c_w = 1 \times 10^{-6}$ psi⁻¹, an initial reservoir pressure of $p_{\mbox{initial}} = 3700$ psi, and an initial water saturation $S_{wi} = 0.2$.  The Corey-Brooks properties are included in the [inputs.yml](inputs.yml) file.

The reservoir has the following wells

|**Well**|**Location**<br> (ft, ft)|**Well type** | **Operating conditions** <br> (ft$^3$/day or psi)|
|:-:|:-:|:-:|:-:|
|1| 5536, 3500| Constant BHP | 2000 |
|2| 5474, 4708| Constant BHP | 2000 |
|3| 3600, 4937| Constant BHP | 2000 |
|4| 2400, 3322| Constant BHP | 2000 |
|5| 2500, 4050| Constant rate water injector | 1000 |

All wells have a radius of $r_w = 0.25$ ft and negligible skin factor.

### Suggestion

 * Because the file [`Nechelik_poro.dat`](Nechelik_poro.dat) has zero porosity values for those grids outside the true reservoir domain, you may get a "divide by 0" error when updating the saturations with the explicit equation.  Please take a look at this [StackOverflow answer](https://stackoverflow.com/questions/26248654/numpy-return-0-with-divide-by-zero) for a hint at how to avoid this.  You may also need this functionality elsewhere in your code to avoid divide-by-zero errors.

## Checking your work

There are no local grading tests. Re-run your Assignment 20 tests, compare the
single-phase limit with Project 2, and inspect pressure and water-saturation
plots. Grading feedback will be posted on submitted commits after the instructor
checker runs.

Implement `Project3` in `project3.py`; bring your completed `assignment13.py`,
`assignment17.py`, `assignment19.py`, and `assignment20.py`. Retain the existing
method interface. Handle zero-porosity cells without nonfinite saturations.
Check the supplied `Nechelik_depth.dat` against your Project 1 work, update it
as needed, and include it with the Python files. Write optional plotting code in `project3.py`, with figures in `results/`.

The supplied `inputs.yml` sets `numerical.time step` to 1 day and
`numerical.number of time steps` to 5: **simulate five days**. It separately sets
`reservoir.depth` to the constant 100 ft used in cell volumes. Keep that configured
input unchanged while checking your Project 1 depth data.

## Codespaces and your previous work

Accept the invitations to your earlier assignment repositories. When creating a
new Codespace, approve read access to those repositories; the request grants no
access beyond repositories your account can already read. A separate API key is
not needed. Existing Codespaces do not receive the extra permissions after a
rebuild; create a new one when necessary. Ask the agent to retrieve your completed
files from your own repositories without overwriting local changes.

## Submission

Ask the agent to **“submit project 3”** using the supplied submission
skill. Review its plan and approve execution. Include only the listed deliverables;
do not change protected inputs, tests, property data, or submission infrastructure.
