## [[Psychtoolbox]] &#8250; [[PsychHardware]] &#8250; [[Daq]] &#8250; [[Utilities]]

Syntax: [[ColorVector]] = get\_color[[(ColorNameString)]]  
  
convert color name to color triple. Color name/triple combinations  
were taken from the Unix X11/R4 rgb.txt file and converted to  
a format matlab would properly interpret.  This function was  
created by Mickey P. Rowe some time around 1993 or 1994.  In June of 2000  
I found out that the switch statement could be used instead of successive   
calls to strcmp.  I suspect that the compiled version is identical, but this  
looks more elegant.  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

