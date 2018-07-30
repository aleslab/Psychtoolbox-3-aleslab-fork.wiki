## [[Psychtoolbox]] &#8250; [[PsychHardware]] &#8250; [[Daq]]

Syntax: [[DeviceIndex]] = [[DaqFind]]  
  
Purpose: To allow various Daq functions to run without explicitly being told  
         the index of the daq in PsychHID's enumeration.  Works iff there  
         is one device.  
  
History: 12/10/07   mpr   consolidated calls from other code  
          1/23/08   mpr   added second attempt option if No daq found  
         11/05/15   mk    Improved error handling in case no Daq found after clear.  
  
see also [[DaqDeviceIndex]] and [[DaqReset]]  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

