### Known issues that need improvement:
#### Also see the Github Issues page for the same/similar list of features that may affect user experience. 

#### Colour consistency of points:
##### I have tried to make all points of the same trajectory have the same colour. However sometimes this does not happen, with labelled and known points of the same trajectory having *very* different colours. In principle this should not happen as points of the same trajectory should have the same scalar value - which used to generate the colour for each glyph. 


#### Slow-ish updating of the scene:
##### When a user changes the time range of display, or even when the trajectory tag of a point is being re-assigned, the scene may seem to freeze for a couple of seconds. This is more likely to happen when there are many points to be visualised, and may also perhaps be dependent on the specs of your computer ?! 

#### Maximum time range of display : 
##### The end time of display is set to a maximum of 30 seconds. Ideally it should vary dynamically according to the dataset fed in. 