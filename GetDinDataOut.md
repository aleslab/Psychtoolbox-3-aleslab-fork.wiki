""# [[GetDinDataOut Datapixx('GetDinDataOut')]]
# [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction

Usage |:--- |`doutValues = Datapixx('GetDinDataOut');` |%%
Although DIN is primarily intended to be a digital _input_ system, it is
possible to turn around these I/Os, to drive outputs at up to 3.3V.
GetDinDataOut returns the data which is being driven onto each pin whose output
has been enabled by SetDinDataDirection.
See DatapixxDin*Demo files for examples.

<<=====See also:=====
SetDinDataDirection, SetDinDataOut<<""