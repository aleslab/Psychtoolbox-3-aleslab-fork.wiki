""# [[Collections PsychHID('Collections')]]
# [[Psychtoolbox]] &#8250; [[PsychHID]].{mex*,dll} subfunction

Usage |:--- |`collections=PsychHID('Collections', deviceNumber)` |%%
Return a flat list of all collections on the specified USB HID device.
A collection is a grouping of elements.
Collections are hierarchical. A collection can contain other collections. Use
the "memberCollectionIndices" field of the returned structures, which indexes
the member collections, to expose the hierarchy.

""