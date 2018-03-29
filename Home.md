## Welcome to the trajectory-assigner wiki!

#### Trajectory-assigner is a Mayavi based visualisation tool that is useful if you have position estimates that need to be assigned to numeric trajectory tags. One set of position estimates is assumed to be reliably assigned to their trajectory tags - called the *known* points. The second set of position estimates is assumed to have been tagged, but may need verification, called the *labelled* points. 

## A use case scenario : 
#### Assigning position estimates to fixed trajectories is a typical problem when tracking animals using acoustic and video tracking simultaneously. The animals can be reliable tagged with individual trajectory numbers on video. The positions of their vocalisations (bird chirps/bat calls etc) however give rise to a confusing point cloud - which can be difficult to assign to separate trajectories without a priori information - especially when there are multiple individuals in the recording. Another potential use case is when the two recording systems have different volumes of recording. eg. video tracking is typically capable of generating position estimates over a more limited volume than acoustic tracking. Thus the point estimates from video tracking can be overlaid with acoustic tracking points, and reliable trajectory assignment can be done over more than the time period of the video recording itself. 

## *known* and *labelled* points in traj-assigner:
#### *Known* points, which are position estimates with trajectory tags from the reliable tracking system are represented as spheres in traj-assigner. *Labelled* points, which are positions estimates with trajectory tags that need verification are represented as cubes.

## Viewing point information: 

#### Clicking on either a *labelled* or a *known* point will provide the information on the x,y,z,time as tuple with 4 entries. Information on whether the point is *labelled* or a *known* is also displayed. The clicked point is highlighted by a white cube-like outline that appears over the clicked point. When points are closely spaced - it may be tricky to click on the desired point, and you may need to shift the scene a bit to a view where the points seem a little more separated. The trajectory tags of all points appear as numbers hovering near the *labelled* and *known* points. 

## Altering time range of display :
#### If there are lots of position estimates from the tracking system it can be confusing to navigate the point cloud. You can alter the time period within which points are displayed by changing the  start and end time sliders at the bottom of the interactive window. 

## Altering trajectory tags:
#### Altering a trajectory tag is done by right-clicking on a *labelled* point. Right-clicking on a cube triggers a pop-up entry box for the user to enter a numeric trajectory tag between 1-99. Clicking on 'Cancel' or closing the entry-box will automatically assign the point to a 'nan' tag ! (a feature to be fixed in the coming releases). 





