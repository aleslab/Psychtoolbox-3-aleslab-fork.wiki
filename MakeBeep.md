## [[Psychtoolbox]] &#8250; [[PsychOneliners]]

[beep,samplingRate] = [[MakeBeep]](freq,duration,[samplingRate])  
  
Compute array that can be used by [[Snd]] to produce a pure tone of specified  
"freq" (Hz) and "duration" (s). The "samplingRate" defaults to  
[[Snd]]('DefaultRate').  
  
    beep = [[MakeBeep]](freq,duration);  
    [[Snd]]('Open');  
    .... do some stuff ....  
    [[Snd]]('Play',beep);  
  
See [[Snd]].  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

