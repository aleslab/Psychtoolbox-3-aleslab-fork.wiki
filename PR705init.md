## [[Psychtoolbox]] &#8250; [[PsychHardware]] &#8250; [[PR705Toolbox]]

[[PR705init]] - Initialize the serial port to talk to the PR-705.  
  
Syntax:  
retval = [[PR705init]]  
retval = [[PR705init]](portString)  
  
Description:  
Initializes the serial port and establishes remote mode for the PR-705.  
  
Input:  
portString (1xN char) - Name of the serial port to use.  
  
Output:  
response (1xN char) - Character data returned from the PR-705.  
  
11/29/12    zlb   Wrote it based on the [[PR670Toolbox]].   




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

