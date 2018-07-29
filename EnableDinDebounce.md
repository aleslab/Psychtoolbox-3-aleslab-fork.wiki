""# [[EnableDinDebounce Datapixx('EnableDinDebounce')]]
# [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction

Usage |:--- |`Datapixx('EnableDinDebounce');` |%%
Enable a 30 millisecond debounce interval on the digital inputs. The first DIN
transition is logged immediately, however successive transitions are ignored for
the next 30 ms. This can be used to remove contact bounce noise from button
boxes.
See DatapixxDin*Demo files for examples.

<<=====See also:=====
DisableDinDebounce, GetDinStatus<<""