# Example usage

Let's say you want to match to a 100uH coil with an AC resistance (measured at the drive frequency) of 100mOhms. The drive frequency is fixed to be 25kHz, and it is being driven by an amplifier with an ideal output impedance of 8 Ohms. 

You want to know what the filter should look like to drive it with a simple unbalanced filter (i.e. no transformers or notches). 

In the Julia REPL first add this package with;

    Julia> ]add https://github.com/EliMattingly22/DesignDriveCoilFilt.jl.git
    Julia> using DesignDriveCoilFilt

Then define the inputs:

    Julia> LDrive = 100e-6
    Julia> RDrive = 100e-3
    Julia> TargetZ = 8
    Julia> DriveFreq = 25e3

Then run the designer:

    Julia> DriveFreq, CurrentVec, Results, SPICE_DF,inputs,InputList,FreqList =  DesignDriveFilter(LDrive,RDrive,TargetZ,DriveFreq)

The output information is mostly in the "SPICE_DF", which is a dataframe that tells the user what the value of each component is referencing the SPICE file: "Filter_Archetype_Damped_2.asc"

One can choose to then optimize for stability with:

    Julia>  MinX, DriveFreq, CurrentVec, Results, SPICE_DF,inputs,InpList,FreqList = DesignDriveFilter_OptimDrift(LDrive,RDrive,TargetZ,DriveFreq;PerturbTxReactance=0.001)

Although sometimes the optimum the function finds is on a sharp peak (the cost functions could use some improvement), so it may be easier to optimize manually. In any case, that is the general functioning of the tool. 

# Output

To interpret the results, you should first look at the "SPICE_DF", which is a table ("DataFrame") that consists of the relevant circuit parameters and compare it to: <img src="https://github.com/EliMattingly22/DesignDriveCoilFilt.jl/blob/main/Images-Docs/Archetype_Topology.png">

That image is the filter "archetype" that the Julia function takes it and then modifies as needed to design the ideal filter. There may seem to be many unnecessary components, but they are generally assigned a near-zero impedance value if not necessary. To write the program, it was much easier to have one base SPICE file to reference, than need many for different edge cases. 

The structure of the SPICE_DF is shown below.

<div id="tab:Basic SPICE DF">

| Row | Type |  Value   | Node 1 | Node 2 |   Name      |  ESR  |
|:---:|:----:|:--------:|:------:|:------:|:-----------:|:-----:|
|  1  |  V   |    1     |   3    |  999   |   “V1”      |   0   |
|  2  |  L   |  0.00021 |   10   |   11   | “LFilt1”    | 0.050 |
|  3  |  C   |  5.62e-7 |   16   |   11   | "CLFilt_C1" |    0  |
|  4  |  R   |  0.001   |   12   |   4    |   "RSrc"    |    0  |
|  5  |  L   |  7.20e-5 |   10   |   16   |   LFilt2    |   0.1 |
|  6  |  C   | 5.626e-7 |   15   |   10   |  CLFilt_C2  |  0    |
|  7  |  L   |  3.60e-5 |   16   |   999  |   LCFilt_L  |  0.03 |
</div>
And continues for the number of passive elements. 

The "Name" refers to the "Archetype" filter seen above.

DriveFreq is the drive frequency used to calculate the filter values

CurrentVec is the vector of currents solved at different frequencies, which can be plotted against FreqList

Results is a matrix that the rows are the node voltages concatenated by the voltage source currents and columns are the different frequencies voltages. See "modified nodal method"

inputs is the input vector where generally there will only be a single "1." at the end representing the single voltage source. It corresponds to the "InputList"



