## [[Psychtoolbox]] &#8250; [[PsychHardware]] &#8250; [[EyelinkToolbox]] &#8250; [[EyelinkBasic]]

USAGE = [[EyelinkUpdateDefaults]](el)   
  
This function passes changes to the calibration defaults structure  
to the callback function. To be called after [[EyelinkInitDefaults]] if any  
changes are made to the output structure of that function.  
  
el=[[EyelinkInitDefaults]](window);  
el.backgroundColour = [[BlackIndex]](window);  
[[EyelinkUpdateDefaults]](el);  
  
27-1-2011 NJ created   
19-12-2012 IA Fix hardcoded callback   




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

