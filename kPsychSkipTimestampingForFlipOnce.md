## [[Psychtoolbox]] &#8250; [[PsychGLImageProcessing]]

rval = kPsychSkipTimestampingForFlipOnce  
  
Return a flag that you can pass as part of the flipFlags for a call to  
[[Screen]]('Hookfunction', windowPtr, 'SetOneshotFlipFlags', flipFlags);  
  
This flag will disable waiting for flip completion (= stimulus onset)  
as well as visual stimulus onset timestamping and timing correctness  
checks during execution of the next [[Screen]]('[[Flip]]') operation.  
  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

