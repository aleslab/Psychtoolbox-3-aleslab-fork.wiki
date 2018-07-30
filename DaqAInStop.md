## [[Psychtoolbox]] &#8250; [[PsychHardware]] &#8250; [[Daq]]

err=[[DaqAInStop]][[(DeviceIndex)]]  
USB-1208FS stop analog input scan. You probably will never need to  
explicitly call this function because it's already called on your behalf  
by [[DaqAInScan]] and [[DaqAInScanEnd]].  
"[[DeviceIndex]]" is a small integer, the array index specifying which HID  
      device in the array returned by [[PsychHID]]('Devices') is interface 0  
      of the desired USB-1208FS box.  
See also Daq, [[DaqFunctions]], [[DaqPins]], [[DaqAInScan]].  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

