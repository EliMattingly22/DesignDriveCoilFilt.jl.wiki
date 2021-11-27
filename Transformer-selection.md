# Overview

The filter is designed to be transformer-couple. This Julia package was mainly designed for the other passive elements, though. This page should help guide the reader towards a reasonably suitable design. 

# Transformer Design

## Introduction
A transformer can be used in the Tx filter for two major reasons:
galvanic isolation, and impedance transformation. The isolation both
prevents common-mode noise from the amplified from coupling into the
filter, as well as limiting the likelihood of a ground loop. The
impedance transformation allows the filter to be operated in the
maximally-linear regime of the amplifier, as well as ensuring it can supply sufficient current

Yet, to implement a transformer without causing more problems than it
solves is non-trivial and must be carefully designed to prevent
excessive losses in the transformer core, distortions, etc. The
requirements of the transformer are as follows:

-   Be composed of a material designed for operation around 25kHz

-   Have a core flux density less than 10% of its saturation flux
    density (to prevent non-linearity)

-   Dissipate no more than 20W of heat (thermal stability, pick your value as needed)

-   Be minimally susceptible to thermal (or other) drifts– i.e. maximize
    temporal stability

-   Have predictable parasitics and incorporate well into the overall
    filter

## Core Flux Density

The first item on the list is rather straightforward and requires
selecting from the manufacturer’s catalog. For this application, a core
material was picked that was specified at or near 25kHz, had low losses,
a low hysteresis constant. Additionally, the core should (ideally) be
easily commercially available. TDK-EPCOS’s N87 core material has been implemented with success. Conceivably,
there is room to optimize this, but as the the requirements are rather
modest, the benefits are likely small.

The second item is ensuring the core flux stays well below saturation.
The core flux density is calculated from:


B<sub>core,pk</sub>= V<sub>pk</sub> / (2 pi N A f)  **Units: [Tesla]** (1)
   


Where V is the peak voltage, N is the number of primary turns, A is the
minimum core area (Units: m<sup>2</sup>) and f is the operating
frequency (Units: Hz). Taking, for example, the ELP 102/20/38 core, in
N87 material we can plug in
*B*<sub>core</sub> = 25mT,f = 25kHz, A = 525*10<sup>−6</sup>*m*<sup>2</sup>, V = 120V
to solve for the minimum number of turns:

N = V<sub>pk</sub>/B<sub>core,pk</sub>2 pi A f} 

N = 120V/0.025T 2 pi 525*10<sup>−6</sup>*m*<sup>2</sup> *25000Hz} = 58 Turns

This value is (approximately) true regardless of the core composition and assumes small Ohmic voltage drops. 

## Window size, current limits

For current limitations, we can begin with a conservative value for
maximum allowable current density of 3A/mm<sup>2</sup>. The minimum
inductor core window size(*W*<sub>*A*</sub>, Units: mm<sup>2</sup>)
can be expressed in terms of maximum current density (*J*<sub>0</sub>,
Units: *A*/mm<sup>2</sup>), and turns:

W\_{A,min} = I<sub>RMS,max</sub>*N/J<sub>0</sub>
    
For 20A RMS, 3A/mm<sup>2</sup>, and 58 turns, that equates to a minimum
window of 386 mm<sup>2</sup>.




---
(1)   This comes from the fact that the voltage induced on an inductor (neglecting IR drop, and for a sine wave) is equal to 2*pi*f*N*Φ, where Φ is the core flux, and equal to B*A. This is derived in many texts, one of which being Magnetic Circuits and Transformers, by E.E. Staff, MIT, 1943