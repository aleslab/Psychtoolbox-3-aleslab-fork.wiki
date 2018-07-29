# [Datapixx('GetDinStatus')](Datapixx-GetDinStatus) 
## [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction


Returns a struct containing the following digital input status information:  
-"dout[[DinLoopback]]" is 1 if digital inputs are driven internally by digital  
outputs, or 0 if digital inputs report real inputs from db-25 connector.  
-"dataDirection" is a mask showing which of the 24 bits are driving their  
outputs.  
-"data[[OutStrength]]" is the drive strength for the ports whose outputs have been  
enabled by [[SetDinDataDirection]].  
-"debounce" is 1 if digital inputs are debounced for 30 milliseconds.  
-"logRunning" is 1 if transition logging is currently active, or 0 if stopped.  
-"buffer[[BaseAddress]]" is the acquisition data buffer base address within the  
Datapixx.  
-"bufferSize" is the number of bytes in the acquisition data buffer.  
-"num[[BufferFrames]]" is the total number of samples which fit in the acquisition  
data buffer.  
-"current[[WriteFrame]]" is the buffer frame which will be written by the next  
acquired sample.  
-"current[[ReadFrame]]" is the buffer frame which will be read by the next call to  
[[ReadDinLog]].  
-"new[[LogFrames]]" = current[[WriteFrame]] - current[[ReadFrame]]. This is the maximum  
number of frames which can be read by the next call to [[ReadDinLog]], without  
causing an underflow.  
-"num[[LogUnderflows]]" is the number of [[ReadDinLog]] underflows which have occurred  
since [[SetDinLog]]. See [[ReadDinLog]] for details.  
See [[DatapixxSimonGame]], [[DatapixxDin]]\*Demo files for examples.  
  


<<=====See also:=====
SetDinLog, StartDinLog, StopDinLog, ReadDinLog
<<