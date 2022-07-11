# 1. Across all tumor types
The following features are automatically computed and reported to the user for all tumor types. Their computation is performed in the MNI reference space, after SyN registration.

## Volume
The total tumor volume in original patient space and MNI space, reported in ml. 

 
## Multifocality
Whether the tumor is multifocal or not, the total number of foci, and the largest minimum distance between two foci (in mm).  

## Laterality
The percentage of the total tumor volume within each hemisphere, and an assessment of midline crossing expressed as true/false.

## Cortical structures
Percentage of the tumor volume overlapping each structure from the MNI atlas, the Harvard-Oxford atlas, and Schaefer atlas (version 7 and 17).  

## Subcortical structures
Percentage of the tumor volume overlapping each structure from the BCB atlas. If no overlap, the minimum distance to the structure is provided (in mm).  

# 2. Glioblastoma specific

## Resectability
Expected residual volumes (in ml) and resection index.  