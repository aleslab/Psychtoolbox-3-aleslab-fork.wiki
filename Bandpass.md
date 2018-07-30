## [[Psychtoolbox]] &#8250; [[PsychSignal]]

w=[[Bandpass]](n,fLow,fHigh) returns a 1xn window, a band-pass filter. The  
elements represent gain at each freq, uniformly spaced from -1 to 1 of  
Nyquist frequency. fLow and fHigh are the positive cut-off frequencies  
on this scale. We pass frequencies in the interval [fLow,fHigh). The  
asymmetric use of bounds guarantees that complementary filters will add  
to 1: [[Bandpass]](n,0,f)+[[Bandpass]](n,f,Inf)==ones(1,n). If fHigh is omitted  
it's assumed to be Inf. Also see Bandpass2.  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

