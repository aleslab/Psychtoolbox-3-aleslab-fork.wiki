## [[Psychtoolbox]] &#8250; [[PsychTests]]

[[MakeTextureTimingTest]]  
  
[[Screen]] 'MakeTexture' both allocates memory to hold an [[OpenGL]] texture and  
loads a MATLAB matrix into the [[OpenGL]] texture. [[TestMakeTextureTiming]]  
times those two steps separately, reporting the fraction of time which  
[[MakeTexture]] spends allocating memory.     
  
On 1GHz G4, [[MakeTexture]] spends less than 3% of its time allocating memory.  
Providing separate [[Screen]] subfuntions to allocate and fill textures would  
gain little.  
  
see also: [[PsychTests]]  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

