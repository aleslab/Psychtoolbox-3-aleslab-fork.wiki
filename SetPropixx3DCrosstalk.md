""# [[SetPropixx3DCrosstalk Datapixx('SetPropixx3DCrosstalk')]]
# [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction

Usage |:--- |`Datapixx('SetPropixx3DCrosstalk', crosstalk);` |%%
Set observed 3D left/right-eye crosstalk (range 0-1). The PROPixx will subtract
this amount of the left/right-eye image from the opposite eye's image. This
should eliminate most crosstalk in 3D applications.

<<=====See also:=====
SetPropixx3DCrosstalkLR, SetPropixx3DCrosstalkRL, GetVideoStatus<<""