## [[Psychtoolbox]] &#8250; [[PsychOptics]]

[[GeislerLSFMinutes]]  Compute Geisler estimate of 2mm pupil human LSF  
   lsf = [[GeislerLSFMinutes]](distance)  
  
   Compute the 2mm pupil LSF from Geisler (1984, JOSA A, 1, pp. 775-782),  
   Figure 1. This is also used in Banks, Geisler & Bennett (1987,Vision  
   Research, 27, 1915-1924).  
  
   They give the parameters of a sum of Gaussians LSF as a function of  
   passed distance.  Distance passed in minutes of arc.  
  
   Return is normalized to a maximum of 1.  
  
   See also [[WestPSFMinutes]], [[WestLSFMinutes]], [[LsfToPsf]], [[PsfToLsf]]  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

