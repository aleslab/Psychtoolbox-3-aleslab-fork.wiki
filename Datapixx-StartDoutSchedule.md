# [Datapixx('StartDoutSchedule')](Datapixx-StartDoutSchedule) 
## [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction


Start running a digital output waveform playback schedule. The actual hardware  
schedule will be initiated by the next [[RegWr]]\* command, and then the first  
waveform sample will hit the digital outputs after the scheduleOnset specified  
in [[SetDoutSchedule]].  
Note that every call to [[StartDoutSchedule]] must be preceeded by a call to  
[[SetDoutSchedule]] (ie: multiple calls to [[StartDoutSchedule]] each require their own  
call to [[SetDoutSchedule)]].  
See [[DatapixxDout]]\*Demo files for examples.  
  


<<=====See also:=====
SetDoutSchedule, StopDoutSchedule, GetDoutStatus
<<