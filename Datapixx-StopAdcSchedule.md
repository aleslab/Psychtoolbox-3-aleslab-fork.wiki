# [Datapixx('StopAdcSchedule')](Datapixx-StopAdcSchedule) 
## [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction


Stop running an ADC analog acquisition schedule. The actual hardware schedule  
will be terminated by the next [[RegWr]]\* command.  
Note that if max[[ScheduleFrames]] was assigned a non-0 value in [[SetAdcSchedule]],  
then the schedule can be left to terminate automatically without having to call  
[[StopAdcSchedule]].  
See [[DatapixxAdc]]\*Demo files for examples.  
  


<<=====See also:=====
SetAdcSchedule, StartAdcSchedule, GetAdcStatus
<<