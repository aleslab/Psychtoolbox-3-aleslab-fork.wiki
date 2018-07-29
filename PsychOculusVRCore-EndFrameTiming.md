""# [[EndFrameTiming PsychOculusVRCore('EndFrameTiming')]]
# [[Psychtoolbox]] &#8250; [[PsychOculusVRCore]].{mex*,dll} subfunction

Usage |:--- |`PsychOculusVRCore('EndFrameTiming', oculusPtr);` |%%
Mark end of a new 3D head tracked render and presentation cycle for Oculus

device 'oculusPtr'.

You usually won't call this function yourself, but [[Screen]]('[[Flip]]') will call it

automatically for you at the appropriate moment.

<<=====See also:=====
StartRender<<""