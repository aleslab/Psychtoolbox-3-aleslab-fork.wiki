## [[Psychtoolbox]] &#8250; [[PsychHardware]] &#8250; [[Daq]]

[params, data] = [[DaqAInScanContinue]][[(DeviceIndex]], options [, wantLiveData=0])  
  
Calls [[DaqAInScan]] with the options set to only continue, and not begin or  
end. You may call [[DaqAInScanContinue]] as many times as you like, to keep  
transferring reports from the system to [[PsychHID]]. Eventually you should   
call [[DaqAInScanEnd]] to end aquisition and get all remaining data.  
  
If you want to retrieve already captured data, set the optional  
'wantLiveData' flag to 1. This will return all already received data in  
the optional return argument 'data', in the same format as [[DaqAInScanEnd]]  
would provide.  
  
See also [[DaqAInScan]], [[DaqAInScanBegin]], [[DaqAInScanEnd]],  
Daq, [[DaqPins]], [[DaqTest]], [[PsychHIDTest]].  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

