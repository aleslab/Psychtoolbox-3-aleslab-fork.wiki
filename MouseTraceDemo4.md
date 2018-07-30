## [[Psychtoolbox]] &#8250; [[PsychDemos]]

[[MouseTraceDemo4]]  
  
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
  
Draw a curve with the mouse. Same as [[MouseTraceDemo]], but asks  
[[Screen]]('[[Flip]]') to not clear the framebuffer after flip. This way,  
we don't need to redraw the whole mouse trace in each frame.  
Uses imaging pipeline via [[PsychImaging]] for optimal performance  
on modern hardware, as opposed to old style method shown in  
[[MouseTraceDemo2]], which was appropriate before the year 2007.  
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
  
See also: [[PsychDemos]], [[MouseTraceDemo]], [[GetMouse]].  
  
### HISTORY  
  
4/1/2013  mk       Derived from [[MouseTraceDemo2]].  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

