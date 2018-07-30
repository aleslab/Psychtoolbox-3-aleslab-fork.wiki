## [[Psychtoolbox]] &#8250; [[PsychPriority]]

[[Rush]](rushedCode, priorityLevel)  
  
Note: This function is not needed anymore. Use [[Priority]]() instead to  
simplify your life. The function is only left for backward compatibility  
to keep old code running.  
  
[[Rush]] runs a critical bit of your Matlab code with minimal interruption by  
other tasks. The first argument is a string containing Matlab code to be  
passed to EVAL. Within the string, you can have multiple statements  
separated by ";" or ",".  
  
The optional "priorityLevel" argument specifies how much to block  
interrupt tasks. Use [[MaxPriority]] to determine the highest priority that  
allows normal operation of the functions you use, e.g. SND and SCREEN  
'WaitBlanking'. We suggest you always call [[MaxPriority]] rather than hard  
coding any particular priorityLevel, so that your program will gracefully  
adapt to run optimally on any computer. Here's a typical use:  
  
 [[Screen]]('Screens'); % Make sure all functions (SCREEN.mex) are in memory.  
 i=0; % Allocate all variables.  
 loop={  
   'for i=1:100;'  
     '[[Screen]](window,''WaitBlanking'');'  
     '[[Screen]](''CopyWindow'',w(i),window);'  
   'end;'  
 };  
 priorityLevel=[[MaxPriority]](window,'WaitBlanking');  
 [[Rush]](loop,priorityLevel);  
  
Allowable 'priorityLevel' settings are described in "help [[Priority]]".  
  
see also: [[Priority]]  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

