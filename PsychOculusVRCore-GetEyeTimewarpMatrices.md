# [PsychOculusVRCore('GetEyeTimewarpMatrices')](PsychOculusVRCore-GetEyeTimewarpMatrices) 
## [[Psychtoolbox]] &#8250; [[PsychOculusVRCore]].{mex*,dll} subfunction


Return eye warp rotation matrices for timewarped undistortion for Oculus device  
'oculusPtr'.  
'eye' which eye to provide the data: 0 = Left, 1 = Right.  
'wait[[ForTimewarpPoint]]' If set to 1, stall execution of calling thread until next  
time warp point is reached. Defaults to zero.  
Return values are 4x4 'eye[[RotStartMatrix]]' and 'eye[[RotEndMatrix]]' for given eye.  
  


<<=====See also:=====

<<