# [[PsychHID]]
## [[Psychtoolbox]] &#8250; [[PsychHID]].{mex*,dll} subfunction

Usage:  
  
  
General commands:  
  
  
rc = PsychHID('KeyboardHelper', commandCode)  
  
  
Support for generic USB-HID devices:  
  
  
numberOfDevices=PsychHID('[NumDevices](PsychHID-NumDevices)')  
numberOfElements=PsychHID('[NumElements](PsychHID-NumElements)',deviceNumber)  
numberOfCollections=PsychHID('[NumCollections](PsychHID-NumCollections)',deviceNumber)  
devices=PsychHID('[Devices](PsychHID-Devices)' [, deviceClass])  
elements=PsychHID('[Elements](PsychHID-Elements)',deviceNumber)  
collections=PsychHID('[Collections](PsychHID-Collections)',deviceNumber)  
elementState=PsychHID('RawState',deviceNumber,elementNumber)  
elementState=PsychHID('[CalibratedState](PsychHID-CalibratedState)',deviceNumber,elementNumber)  
[keyIsDown,secs,keyCode]=PsychHID('KbCheck' [, deviceNumber][, scanList])  
[report,err]=PsychHID('GetReport',deviceNumber,reportType,reportID,reportBytes)  
err=PsychHID('SetReport',deviceNumber,reportType,reportID,report)  
[reports,err]=PsychHID('GiveMeReports',deviceNumber,[reportBytes])  
err=PsychHID('ReceiveReports',deviceNumber[,options])  
err=PsychHID('ReceiveReportsStop',deviceNumber)  
  
  
Queue based keyboard queries: See 'help KbQueueCreate' for explanations:  
  
  
PsychHID('KbQueueCreate', [deviceNumber], [keyFlags])  
PsychHID('KbQueueRelease' [, deviceIndex])  
[navail] = PsychHID('KbQueueFlush' [, deviceIndex][, flushType=1])  
PsychHID('KbQueueStart' [, deviceIndex])  
PsychHID('KbQueueStop' [, deviceIndex])  
[keyIsDown, firstKeyPressTimes, firstKeyReleaseTimes, lastKeyPressTimes, lastKeyReleaseTimes]=PsychHID('KbQueueCheck' [, deviceIndex])  
secs=PsychHID('KbTriggerWait', KeysUsage, [deviceNumber])  
[event, navail] = PsychHID('KbQueueGetEvent' [, deviceIndex][, maxWaitTimeSecs=0])  
  
  
Support for access to generic USB devices: See 'help ColorCal2' for one usage example:  
  
  
usbHandle = PsychHID('OpenUSBDevice', vendorID, deviceID [, configurationId=0])  
PsychHID('CloseUSBDevice' [, usbHandle])  
outData = PsychHID('USBControlTransfer', usbHandle, bmRequestType, bRequest, wValue, wIndex, wLength, inData)  
  

  returnValues=[[PsychHID]](subcommand, arg1 [,arg2] ...)  
     
  OSX, Linux, Windows with GNU/Octave or Matlab version R2007a and later:  
     
  [[PsychHID]] is a MEX file that communicates with any USB device that  
  is HID-compliant. The Universal Serial Bus (USB) is quite popular, and  
  there are many USB devices that conform to the Human Interface Device  
  (HID) class.  Typical HID devices are keyboards, mice and joysticks. That  
  is what the HID class was designed for, but manufacturers of more exotic  
  input and output devices, including audio breakout boxes and data  
  acquisition devices, have also opted to be HID-compliant.  
    
  In the OS9 and Win Psychtoolbox, most functions that accept user input  
  were implemented as device-specific mex files. In the OSX Psychtoolbox  
  they are M files that all call [[PsychHID]], just one MEX for the many kinds  
  of input device.  For example, in the OSX Psychtoolbox, Gamepad (formerly  
  named "Joystick") and [[KbCheck]] are M functions that call [[PsychHID]].  For  
  user programs, it is easier to call these special-purpose functions (with  
  self-documenting names), which call [[PsychHID]], than to call [[PsychHID]]  
  directly. [[PsychHID]] is more general, but also more complicated. However,  
  if you acquire a novel input/output device that is HID-compliant, you can  
  access it through [[PsychHID]]. [[PsychHID]] can distinguish between multiple  
  devices of the same type by their serialNumber or locationID.   
    
  NOT RESPONDING? If [[PsychHID]] is not responding, try quitting and  
  restarting MATLAB. We find that this reliably restores normal  
  communication.   
    
  MS-Windows and GNU/Linux: [[PsychHID]] uses the free/open-source libusb-1.0  
  library (http://libusb.org) as a backend for low-level device control.  
  libusb is licensed under [[LGPLv2]]+ license. [[PsychHID]] also uses the BSD  
  licensed HIDAPI library (http://www.signal11.us/oss/hidapi/) as backend  
  for USB-HID access.  
   
  On Linux and Windows, not all [[PsychHID]] subfunctions are implemented, as  
  certain functionality can be handled in a better or different way on  
  those systems. USB-HID low-level access, and USB low-level access is  
  implemented though.  
   
  MS-Windows: You must manually install the libusb-1.0.dll library on your  
  system to use [[PsychHID]]. A working version is contained in the  
  Psychtoolbox/[[PsychContributed]] folder. More recent versions may be  
  downloaded from the official project website:  
   
  http://libusb.org/wiki/windows\_backend  
   
  HELP: Like [[Screen]], [[PsychHID]] has built-in help. For a list of [[PsychHID]]  
  subcommands enter "[[PsychHID]]" at the MATLAB command line:  
    
  \>\> [[PsychHID]]  
  Usage:  
  number[[OfDevices]]=[[PsychHID]]('[[NumDevices]]')  
  number[[OfElements]]=[[PsychHID]]('[[NumElements]]',deviceNumber)  
  number[[OfCollections]]=[[PsychHID]]('[[NumCollections]]',deviceNumber)  
  devices=[[PsychHID]]('Devices')  
  elements=[[PsychHID]]('Elements',deviceNumber)  
  collections=[[PsychHID]]('Collections',deviceNumber)  
  elementState=[[PsychHID]]('[[RawState]]',deviceNumber,elementNumber)  
  elementState=[[PsychHID]]('[[CalibratedState]]',deviceNumber,elementNumber)  
  [key[[IsDown]],secs,keyCode]=[[PsychHID]]('[[KbCheck]]',[deviceNumber])  
  [report,err]=[[PsychHID]]('[[GetReport]]',deviceNumber,reportType,reportID,reportBytes)  
  err=[[PsychHID]]('[[SetReport]]',deviceNumber,reportType,reportID,report)  
     
  For help on a specific [[PsychHID]] subcommand, call [[PsychHID]] with the  
  subcommand suffixed with a question mark, for example:  
     
    \>\> [[PsychHID]] [[NumDevices]]?  
    Usage:  
    number[[OfDevices]]=[[PsychHID]]('[[NumDevices]]')  
    Return the the number of USB HID devices connected to your computer.  
     
  [[PsychHIDTest]] shows a list of all the HID-compliant devices.  
     
  [[PsychHID]] on OS/X links against Apples HID Utilities library.  For information on  
  how to program HID devices on OS X in C or Objective C see the HID  
  utilities project, its companion project, HID Explorer and related:  
  http://developer.apple.com/samplecode/HID\_Utilities\_Source/HID\_Utilities\_Source.html  
  http://developer.apple.com/samplecode/HID\_Explorer/HID\_Explorer.html  
  http://developer.apple.com/samplecode/Hardware/idx[[HumanInterfaceDeviceForceFeedback]]-date.html  
     
  OS9 & Windows with Matlab versions older than R2007a: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
     
  [[PsychHID]] does not exist in these Psychtoolboxes.  The OS9 and  
  WIN Psychtoolbox functions that read from user input devices use mex  
  files specific to each input device.  
  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
     
  See also: [[PsychHIDTest]], Daq, [[DaqTest]], [[KbCheck]], Gamepad, [[PsychHardware]].   
  web http://psychtoolbox.org/usb.html -browser;  
  


