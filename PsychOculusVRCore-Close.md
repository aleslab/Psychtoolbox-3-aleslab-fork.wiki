""# [[Close PsychOculusVRCore('Close')]]
# [[Psychtoolbox]] &#8250; [[PsychOculusVRCore]].{mex*,dll} subfunction

Usage |:--- |`PsychOculusVRCore('Close' [, oculusPtr]);` |%%
[[Close]] connection to Oculus Rift device 'oculusPtr'. Do nothing if no such device

is open.

If the optional 'oculusPtr' is omitted, then close all open devices and shutdown

the driver, ie. perform the same cleanup as if 'clear PsychOculusVRCore' would

be executed.

<<=====See also:=====
Open<<""