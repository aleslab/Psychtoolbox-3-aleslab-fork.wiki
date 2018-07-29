""# [[SetVideoStereoEye Datapixx('SetVideoStereoEye')]]
# [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction

Usage |:--- |`Datapixx('SetVideoStereoEye', eye(1=Left,0=Right));` |%%
Manually set the VESA stereo connector to output either Left or Right eye
signal.
Note that this function is here in case manual control is absolutely required;
however, see SetVideoVerticalStereo for a much more robust way to drive stereo
goggles.

<<=====See also:=====
SetVideoVerticalStereo, GetVideoStatus<<""