The TrajAssigner takes two input Pandas DataFrames, the 'known' and 'labelled' datasets. The two DataFrames have identical information on the localised points, except for changes in their column names to distinguish them. 

The 'known' DataFrame needs to have the following columns:
#### x_knwn : float. x coordinate
#### y_knwn : float. y coordinate
#### z_knwn : float. z coordinate 
#### t_knwn : 0<float. time stamp of the localisation
#### traj_num : integer. Trajectory number associated with the localisation


The 'labelled' DataFrame needs to have the following columns:
#### x : float. x coordinate
#### y : float. y coordinate
#### z : float. z coordinate 
#### t : 0<float. time stamp of the localisation
#### traj_num : integer. Trajectory number associated with the localisation
