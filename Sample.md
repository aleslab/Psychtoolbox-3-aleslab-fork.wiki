## [[Psychtoolbox]] &#8250; [[PsychProbability]]

 [Y,index] = [[Sample]](X)  
  
 Returns a random sample from X.  
 If X is a vector, returns a scalar sample from X, so Y = X(index).  
 If X is an m-by-n matrix, m\>1 && n\>1, samples each column of X:  
    for j=1:n, Y(j)=X(index(j),j).  
  
 Also see [[RandSample]], [[Shuffle]], SORT, and [[Randi]].  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

