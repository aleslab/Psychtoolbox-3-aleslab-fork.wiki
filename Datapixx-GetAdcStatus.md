# [Datapixx('GetAdcStatus')](Datapixx-GetAdcStatus) 
## [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction


Returns a struct containing the following ADC status information:  
-"dac[[AdcLoopback]]" is 1 if ADC inputs are driven internally by DAC outputs, or 0  
if ADC inputs report real analog inputs.  
-"freeRunning" is 1 if ADC hardware is sampling continuously, or 0 if it only  
samples on ADC acquisition schedule ticks.  
-"scheduleRunning" is 1 if the analog acquisition schedule is currently running,  
or 0 if stopped.  
-"scheduleOnset" is the programmed delay in seconds between [[StartAdcSchedule]]  
execution, and the first ADC sample acquisition.  
-"scheduleRate" is the rate at which subsequent ADC samples are acquired.  
-"schedule[[RateUnits]]" is the programmed units of scheduleRate:  
   1: samples per second  
   2: samples per video frame  
   3: seconds per sample  
-"numChannels" is the number of ADC channels scheduled for acquisition.  
-"chan[[SelString]]" is a string with one selection status character per ADC  
channel. If the channel is not scheduled, the character is '-'; otherwise, the  
status character is the channel number (eg: '01234567--------' means that  
channels 0 to 7 are stored in the acquisition buffer, but channels 8-15 are  
not).  
-"chan[[RefString]]" is a string with one reference status character per ADC  
channel:  
   '-': single ended, referenced to ground  
   'D': fully differential, referenced to adjacent channel  
   '0': differential, referenced to REF0  
   '1': differential, referenced to REF1  
-"buffer[[BaseAddress]]" is the acquisition data buffer base address within the  
Datapixx.  
-"bufferSize" is the number of bytes in the acquisition data buffer.  
-"num[[BufferFrames]]" is the total number of samples which fit in the acquisition  
data buffer.  
-"current[[WriteFrame]]" is the buffer frame which will be written by the next  
acquired ADC sample.  
-"current[[ReadFrame]]" is the buffer frame which will be read by the next streaming  
call to [[ReadAdcBuffer]].  
-"new[[BufferFrames]]" = current[[WriteFrame]] - current[[ReadFrame]]. This is the maximum  
number of frames which can be read by the next call to [[ReadAdcBuffer]] in  
streaming mode, without causing a streaming underflow.  
-"max[[ScheduleFrames]]", if non-0, is the value of current[[WriteFrame]] which will  
automatically stop the schedule.  
-"num[[StreamUnderflows]]" is the number of [[ReadAdcBuffer]] streaming underflows which  
have occurred since [[SetAdcSchedule]]. See [[ReadAdcBuffer]] for details.  
-"num[[StreamOverflows]]" is the number of [[ReadAdcBuffer]] streaming overflows which  
have occurred since [[SetAdcSchedule]]. See [[ReadAdcBuffer]] for details.  
See [[DatapixxAdc]]\*Demo files for examples.  
  


<<=====See also:=====
SetAdcSchedule, StartAdcSchedule, StopAdcSchedule, ReadAdcBuffer
<<