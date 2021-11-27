# Julia Circuit Simulations

To expedite the process of simulating the filters, a circuit simulation was developed in the Julia programming
language(“Julia”). Julia was picked for its excellent speed, open-source
nature, and user-friendly interface. Packages already exits for this
such as ACME.jl, LTSPICE.jl, but these are both designed for transient
simulations with active components, whereas these circuits only need AC
small-signal simulations. This speeds it up by orders of magnitude and
facilitates system manipulation.

The first step in the simulation process was interpreting a LTSPICE
netlist file. It may look like:

    * [path]\Filter_Archetype_Damped_2.asc
    V1 N013 0 AC 1
    LFilt1 N006 N005 100u Rser=100m
    CLFilt_C1 N001 N006 400n
    RSrc N005 N013 1m
    LFilt2 N007 N001 100u Rser=100m
    ...[file trimmed for brevity's sake]...
    LDamp N008 N003 1p
    CDamp N004 N008 10
    RDamp2 N004 N003 1Meg
    .ac oct 1k 1k 500k
    .backanno
    .end

Where each line represents a component. For instance,

    V1 N013 0 AC 1

represents an independent voltage source between nodes “N013” and “0”,
which is ground, and is an AC source of magnitude 1V.

    LFilt2 N007 N001 100u Rser=100m

is an inductor with name “LFilt2”, is between nodes “N007” and “N001”,
has a value of 100*μ*H, and a series resistance of 100mOhms. This
interpretation is done for each component, and the nodes are given
numeric values (which enables indexing in matrices). The information is
stored in a “DataFrame” and structured as follows:

<div id="tab:Basic SPICE DF">

| Row | Type |  Value   | Node 1 | Node 2 |   Name   |  ESR  |
|:---:|:----:|:--------:|:------:|:------:|:--------:|:-----:|
|  1  |  V   |    1     |   3    |  999   |   “V1”   |   0   |
|  2  |  L   | 0.000100 |   10   |   11   | “LFilt1” | 0.100 |

Example of a basic SPICE Dataframe. The Node 999 represents ground, and
all values are numeric except the name and type, which are strings.

</div>

This is continued for however many elements there are. By using this
data structure, it is convenient to visually inspect it for issues (or
curiosity), and it is easy to index or modify within other functions.
The node order indicates directionality.

To go from this table (Dataframe) to a functional matrix, which can
simulate a circuit operation. I used the Modified
Nodal Analysis (“MNA”) method. This is also the method discussed in the original SPICE thesis[1]. MNA is useful because it can accommodate both
independent current and voltage sources, and the structure of the
underlying matrix is rather simple to conceive. The matrix in MNA is
generally the admittances and so will be referred to as **Y**, and is
generated for each frequency. As the matrix is small and square, so the
inversion is simple. To get the resultant currents and voltages:
**V** = **Y**<sup>−1</sup> \* **I**

Where **V** is a vector of node voltages concatenated with currents in
the voltage sources, and **I** is a vector of independent input currents
(for these purposes, all zeros) concatenated with independent voltages
(for this application, a single ‘1’). See refs. for further details.
Note also that the node number in the dataframe represents the
*i*<sup>*t**h*</sup> element in the respective vector or matrix.

To illustrate how to go from the node voltages (the solution) to
currents in each element, it is easiest to reference the following
pseudo-code:

    Determine element of interest (if all, loop thorough all)
    Find row in dataframe that the ``Name'' column matches the element of interest
    In that row save the ``Node1'' and ``Node2'' values
        (for example they may be: n1, n2, both integers)
        
    Voltage differential = V[n2] - V[n2]

    Total Element Impedance = __(Depends on type)__ + ESR
    Current = Voltage differential / Total Element Impedance

The power for inductors and resistors is trivial to derive
(*I*<sup>2</sup>*R*, where R is ESR for inductors). For capacitors, the
loss tangent is required. For example on Celem’s website, it lists the
value as tanδ = 2 * 10<sup>−4</sup>, so the ESR is taken to be:
ESR<sub>Cap</sub> = tanδ * X<sub>C</sub>
where X<sub>C</sub> is the reactance.

While the text above describes generally how the analysis algorithms
work, to implement a flexible filter designer package, first an
“archetype” filter is built in LTSPICE, with elements assigned for any
conceivable filter permutations, but with unassigned elements such that
they are effectively shorted (or open, depending on context, e.g. 10F
for an unused series capacitor). The core filter designer function
simply takes in the “archetype” net-list, and then modifies the values
in the dataframe as necessary. With this approach, the circuit can be
pragmatically modified and optimized using built-in optimization
packages (e.g. Optim.jl).

To determine the drift coefficient, each component’s value
(Dataframe.Value\[i\] for all ‘i’) is perturbed by some *δ* and the
current in the drive coil is compared in the before and after state. It is also possible to simulate the power
dissipation in each component, and then given some temperature
coefficient, and thermal resistivity to ambient air, determine how the
filter will change when it reaches its steady state, although this is
more challenging, mainly in accurately predicting the thermal
resistivity of each component.

  [1]:   Laurence W. Nagel. “SPICE2: A Computer Program to Simulate Semiconductor Circuits”.PhD thesis. University of California, Berkeley, 1975
  [2]:   U.  V.  Wali,  R.  N.  Pal,  and  B.  Chatterjee.  “On  the  Modified  Nodal  Approach  to  NetworkAnalysis”. In:Proceedings  of  the  IEEE73.3 (1985), pp. 485–487.issn: 15582256.doi:10.1109/PROC.1985.13168