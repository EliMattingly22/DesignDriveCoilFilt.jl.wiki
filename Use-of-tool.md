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