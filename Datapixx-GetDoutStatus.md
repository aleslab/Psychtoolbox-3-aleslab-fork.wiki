# [Datapixx('GetDoutStatus')](Datapixx-GetDoutStatus) 
## [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction


Returns a struct containing the following digital output status information:  
-"buttonSchedules" is 1 if DIN button presses cause automatic DOUT schedules.  
-"backlightPulse" is 1 if LCD backlight LED enables are gated by DOUT15.  
-"scheduleRunning" is 1 if digital output waveform playback schedule is  
currently running, or 0 if stopped.  
-"scheduleOnset" is the programmed delay in seconds between [[StartDoutSchedule]]  
execution, and the first TTL output update.  
-"scheduleRate" is the rate at which the generated waveform is sampled.  
-"schedule[[RateUnits]]" is the programmed units of scheduleRate:  
   1: samples per second  
   2: samples per video frame  
   3: seconds per sample  
-"buffer[[BaseAddress]]" is the waveform data buffer base address within the  
Datapixx.  
-"bufferSize" is the number of bytes in the waveform data buffer.  
-"num[[BufferFrames]]" is the total number of samples which fit in the waveform data  
buffer specified in [[SetDoutSchedule]].  
-"current[[WriteFrame]]" is the buffer frame which will be written by the next  
streaming call to [[WriteDoutBuffer]].  
-"current[[ReadFrame]]" is the current buffer frame being sent to the digital  
outputs  
-"free[[BufferFrames]]" = num[[BufferFrames]] - (current[[WriteFrame]] - current[[ReadFrame]]).  
This is the maximum number of frames which can be written by the next call to  
[[WriteDoutBuffer]] in streaming mode, without causing a streaming overflow.  
-"max[[ScheduleFrames]]", if non-0, is the value of current[[ReadFrame]] which will  
automatically stop the schedule.  
-"num[[StreamUnderflows]]" is the number of [[WriteDoutBuffer]] streaming underflows  
which have occurred since [[SetDoutSchedule]]. See [[WriteDoutBuffer]] for details.  
-"num[[StreamOverflows]]" is the number of [[WriteDoutBuffer]] streaming overflows which  
have occurred since [[SetDoutSchedule]]. See [[WriteDoutBuffer]] for details.  
See [[DatapixxDout]]\*Demo files for examples.  
  


<<=====See also:=====
SetDoutSchedule, StartDoutSchedule, StopDoutSchedule, WriteDoutBuffer
<<