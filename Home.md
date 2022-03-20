## Still under construction
# [How to use filter designer](https://github.com/EliMattingly22/DesignDriveCoilFilt.jl/wiki/Use-of-tool)
# Motivation 
The "filter" which I'm using colloquially to include the other associated circuit elements such as transformers and impedance matching, is essential to a successful system. It allows for stability in the current, background signal suppression, etc. Without a proper system the noise may be orders of magnitude higher, and the current is very likely to be unstable as it heats up, and substantially more effort will go to cooling components. The following sections motivate the use and design. 



## Power transfer and impedance matching

## Drive coil magnetism versus SPIONs
Consider the amplitude of the magnetic moments of the target
received signal at 3f0 of 500 ng of Synomag D with an ideal square-wave
magnetic response (as if it were driven very rapidly into saturation,
which is a generous/best-case assumption). The datasheet states it
saturates at 100 Am^2/kg, and the third harmonic has roughly
a third the amplitude of the fundamental, so 500 ng at 3f0 will be:

3f0, SynomagD = 100Am^2/kg*500*10^(-12)kg /3 = 1.7*10^(-8)
 
The drive coil produces a magnetic moment of (Turns x Current x cross-sectional area)
on the order of 100Am<sup>2</sup> with 0.1% THD if driven directly
from a reasonable amplifier, and the gradiometer achieves (-60dBc)
cancellation (optimistically, as it is less effective at cancelling
harmonics than the fundamental). These combined mean the 3f0 component
of the drive coil’s magnetic moment is on the order of
1 \* 10<sup>−4</sup>Am<sup>2</sup>, many orders of magnitude higher
than the target signal level. Thus a strong filter is used to mitigate
this. These approximations suggest the filter should attenuate the
magnitude of the distortions in the field by approximately 80 dBc by the
3f0 component. 