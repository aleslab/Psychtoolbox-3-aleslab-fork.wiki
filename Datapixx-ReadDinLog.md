# [Datapixx('ReadDinLog')](Datapixx-ReadDinLog) 
## [[Psychtoolbox]] &#8250; [[Datapixx]].{mex*,dll} subfunction


Upload digital input data from a Datapixx internal log buffer to the local host.  
-"numFrames" is the number of frames to upload, and should not exceed  
new[[LogFrames]] returned by [[GetDinStatus]]. If numFrames argument is missing,  
[[ReadDinLog]] will return all remaining logged data.  
-"logData" is a row vector of acquired digital input values. Each column of the  
vector contains an unsigned integer with the new state of digital inputs 0 to 15  
after a transition.  
-"logTimetags" is a row vector of acquisition timetags, indicating when the  
corresponding transition to the state in logData occurred. The timetags are in  
double precision seconds since Datapixx powerup. Response times can be  
calculated by calling [[SetMarker]]() at stimulus onset, then subtracting  
[[GetMarker]]() from the logged timetags.  
-"underflow" is set to 1 if calls to [[ReadDinLog]] read too many frames. The  
new[[LogFrames]] field returned by [[GetDinStatus]] indicates the maximum number of  
frames which can be read by [[ReadDinLog]]. If more than this number of frames is  
read, an underflow occurs and there will be errors in the logged data. In  
addition to returning an underflow flag, the num[[LogUnderflows]] field returned by  
[[GetDinStatus]] will be incremented.  
See [[DatapixxSimonGame]], [[DatapixxDin]]\*Demo files for examples.  
  


<<=====See also:=====
SetDinLog, StartDinLog, StopDinLog, GetDinStatus
<<