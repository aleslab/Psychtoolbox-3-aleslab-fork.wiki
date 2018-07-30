## [[Psychtoolbox]] &#8250; [[PsychGamma]]

err=[[MonitorGammaError]](p,x,y)  
Returns mean squared error of fit of y data by [[MonitorGamma]] function of x. The  
[[MonitorGamma]] parameters are x0=p(1) and gamma=p(2). We constrain 0^2 x 0^2 1 and  
gamma^3 0, and augment the error when they are out of bounds, so that minimization  
will always settle on in-bound values.  
  
Denis Pelli 5/26/96  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

