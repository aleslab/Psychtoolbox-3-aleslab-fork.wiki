## [[Psychtoolbox]] &#8250; [[PsychOneliners]]

modelName=[[MacModelName]]  
Return the model name of the Macintosh.   
  
OSX: Get the computer identifier as reported by open firmware.  In the  
OSX Psychtoolbox that is provided in the struct returned by  
[[Screen]]('Computer'). Convert that identifier to Apple's marketing  
name for the computer.  To do that we use the mapping of identifier to  
product names found in:  
/System/Library/[[SystemProfiler]]/[[SPPlatformReporter]].spreporter/Contents/  
 Resources/English.lproj/Localizable.strings.    
There is no official Apple-recommended way to uncover the marketing  
name. However, this method works and should be reasonably robust.  
  
See also: [[Screen]]('Computer?'), [[[[OSName]]]], [[AppleVersion]]  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

