## [[Psychtoolbox]] &#8250; [[PsychOneliners]]

 [[UniqueCell]]    Get unique rows from cell array  
  
 Description: like unique(x,'rows'), but supports cell arrays, and these  
   cell arrays can have columns with different types  
  
 Usage: [Y,IA,IC] = [[UniqueCell]](X)  
  
 Input:  
     X: the cell array to be processed.  
  
 Output:  
     Y: contains the same values as in A but with no repetitions. Y will  
        be sorted.  
    IA: index vector IA such that C = A(IA,:).  
    IC: index vector IC such that A = C(IC,:).  
  
 Note that this function has only been tested on mixed cell arrays  
 containing character strings and numeric values.  




<div class="code_header" style="text-align:right;">
  <span style="float:left;">Path&nbsp;&nbsp;</span> <span class="counter">Retrieve <a href=
  "https://raw.github.com/Psychtoolbox-3/Psychtoolbox-3/beta/%s">current version from GitHub</a> | View <a href=
  "https://github.com/Psychtoolbox-3/Psychtoolbox-3/commits/beta/%s">changelog</a></span>
</div>
<div class="code">
  <code>%s</code>
</div>

