<img width="691" alt="image" src="https://github.com/user-attachments/assets/21cc2956-ecfa-4620-85af-de9db98bfec3">

## Introduction

The native **ROMS 4D-Var** observation file and **H(x)** operators have been refactored to use multiple hierarchical **IODA-type** enhanced **NetCDF-4** files with first-level grouping. The main objective is to create **IODA** observation files that can be utilized in both the **native ROMS 4D-Var** drivers and any **ROMS-JEDI** data assimilation algorithm. The data assimilation output is also stored in **IODA** files, organized into new groups for diagnostics and post-processing. Unlike the classic **native ROMS NetCDF** files, the input **IODA** files remain unmodified during data assimilation. Eventually, the single **native ROMS 4D-Var** file will be deprecated.

> [!IMPORTANT]
> Please use the C-preprocessing option **`IODA_OBS`** to active using multiple **IODA** observation files and associated **H(x)** operators. C-preprocessing removes the legacy, native, single classic **ROMS-4DVAR NetCDF** file processing. It is obsolete, but we keep it for backward compatibility.

The strategy is to have one or more **IODA** files for each variable in the control vector, such as **SSH**, **SST**, **SSS**, **HF radar** velocities, **temperature**, and **salinity**, as individual files in a particular data assimilation cycle. A file can include multiple variables that represent vectors (**u**- and **v**-momentum) and spectral data with specified coordinates (**longitude**, **latitude**, **depth**, and **time**). It may also contain multiple scalar variables at precise locations, such as temperature (**T**) and salinity (**S**) profiles, or biological profiles for various ecosystem state variables. Additionally, secondary variables may be included to compute a control variable using an elaborate operator. This setup provides significant flexibility to apply time-averaged and/or area-averaged **H(x)** operators to individual observation streams, including altimetry data (**SWAP**), microwave **SST**, satellite-derived **SSS** (**SMAP**, **SMOS**), and HF radar velocity (**CODAR**).

| Altimetry ADT    | SMAP Satellite SSS  | HF-Radar Velocity |
:-----------------:|:--------------:|:---------------:
|<a href="https://github.com/user-attachments/assets/2ab9a286-49ba-46dc-9755-4a2c6ca1929e"> <img width="400" alt="ADT" src="https://github.com/user-attachments/assets/2ab9a286-49ba-46dc-9755-4a2c6ca1929e" /></a> | <a href="https://github.com/user-attachments/assets/b798eb49-76f7-4377-92b8-7564a2a5ce63"> <img width="400" alt="SSS" src="https://github.com/user-attachments/assets/b798eb49-76f7-4377-92b8-7564a2a5ce63" /></a> | <a href="https://github.com/user-attachments/assets/5052fd80-abdd-482c-ab6e-c7f652a353c9"> <img width="400" alt="CODAR" src="https://github.com/user-attachments/assets/5052fd80-abdd-482c-ab6e-c7f652a353c9" /></a> |

## IODA Observations

The Interface for Observation Data Access (**IODA**) is a standardized data assimilation format that includes input observation and output diagnostic files. The Joint Center for Satellite Data Assimilation (**JCSDA**) developed it as part of its Joint Effort for Data asimilation Integration (**JEDI**) framework to facilitate processing of various observation data streams. **IODA** files are structured as hierarchical NetCDF-4 files that use the underlying **HDF5** data model. This structure allows organization similar to subdirectories within a file.

Different groups within an **IODA** file can contain variables with the same name without conflict. This feature lets you store various data properties, including observation values, observation errors, quality control flags, model **H(x)** values, background errors, innovations, increments, residuals, and more.

---

In **IODA**, an enhanced **NetCDF-4 file**, consists of several components, including: **`dimensions`**, **`dimension variables`**, **`global attributes`**, **`groups`**,  and **`group variables`**:

``` c
dimensions:
	Location = 10332 ;
	nvars = 2 ;
	survey = 72 ;
variables:
  ...

// global attributes:
		:_ioda_layout = "ObsGroup" ;
		...

group: MetaData {
  variables:
    ...
  } // group MetaData

group: ObsError {
  variables:
    ...
  } // group ObsError

group: ObsValue {
  variables:
    ...
  } // group ObsValue

group: PreQC {
  variables:
    ...
  } // group PreQC
}
```
The **MetaData** Group contains variables that describe each observation's multidimensional coordinates and other characteristics. This group is the top level of the hierarchical structure in the **IODA** file. Additional variables provide unique functionality in native **ROMS 4D-Var** and **ROMS-JEDI** applications without affecting compatibility with the general **JEDI** building blocks.

| MetaData Variables | Algorithms        | Description |
|--------------------|-------------------|-------------|
| **dateTime**       | **JEDI**/native   | **Time** for each observation (seconds since reference date-time) |
| **depth**          | **JEDI**/native   | **Depth** below sea level for each observation (meter; negative) |
| **latitude**       | **JEDI**/native   | **Latitude** for each observation (degrees_north) |
| **longitude**      | **JEDI**/native   | **Longitude** for each observation (degrees_east) |
| **sequenceNumber** | **JEDI**          | Original **sequence order** to unmap parallel Round Robin **IODA** processing | 
| **variables_name** | **JEDI**          | **UFO/IODA** observation **standard name** (string) |
|  |  |  |
| **dateTimeAverageBegin** | native **ROMS** | Observation **start** of **time-averaged** window (seconds since reference date-time) |  
| **dateTimeAverageEnd**   | native **ROMS** | Observation **end** of **time-averaged** window (seconds since reference date-time) | 
| **provenance**           | native **ROMS** | Observation **origin** identifier (integer) |
| **spatialAverage**       | native **ROMS** | Half-length of **spatial-averaged** filter scale for **H(x)** computation |
| **stateID**              | native **ROMS** | Internal **ROMS** state vector variable indentifier associtated with observation (integer)|
| **surveyIndex**          | native **ROMS** | Observation **survey time** indices (integer) as they appear in **dateTime** |
| **surveyTime**           | native **ROMS** | Observation **survey time** (seconds since reference date-time) |
| **x_grid**               | native **ROMS** | Fractional **X**-grid location for each observation (floating-point) |
| **y_grid**               | native **ROMS** | Fractional **Y**-grid location for each observation (floating-point) |
| **y_grid**               | native **ROMS** | Fractional **Z**-grid location for each observation (floating-point) |

Here is an example of the **MetaData** schema demonstrating the current group variables. The design is expandable, allowing you to add variables as needed for new observational data streams and complex **H(x)** operators.

``` c
group: MetaData {
  variables:
  	int64 dateTime(Location) ;
  		dateTime:long_name = "elapsed observation time since reference" ;
  		dateTime:units = "seconds since 2019-08-27T00:00:00Z" ;
  		dateTime:_FillValue = -2147483643LL ;
  	int64 dateTimeAverageBegin(Location) ;
  		dateTimeAverageBegin:long_name = "start of time averaging filter" ;
  		dateTimeAverageBegin:units = "seconds since 2019-08-27T00:00:00Z" ;
  		dateTimeAverageBegin:filter = "12-hour half-length averaging" ;
  		dateTimeAverageBegin:_FillValue = -2147483643LL ;
  	int64 dateTimeAverageEnd(Location) ;
  		dateTimeAverageEnd:long_name = "end of time averaging filter" ;
  		dateTimeAverageEnd:units = "seconds since 2019-08-27T00:00:00Z" ;
  		dateTimeAverageEnd:filter = "12-hour half-length averaging" ;
  		dateTimeAverageEnd:_FillValue = -2147483643LL ;
  	float depth(Location) ;
  		depth:long_name = "observation depth below sea level" ;
  		depth:units = "meter" ;
  		depth:negative = "downwards" ;
  		depth:_FillValue = 1.e+37f ;
  	float latitude(Location) ;
  		latitude:long_name = "observation latitude" ;
  		latitude:units = "degrees_north" ;
  		latitude:_FillValue = 1.e+37f ;
  	float longitude(Location) ;
  		longitude:long_name = "observation longitude" ;
  		longitude:units = "degrees_east" ;
  		longitude:_FillValue = 1.e+37f ;
  	int provenance(Location) ;
  		provenance:long_name = "observation origin identifier" ;
  		provenance:_FillValue = 0 ;
  	int sequenceNumber(Location) ;
  		sequenceNumber:long_name = "observation sequence number" ;
  		sequenceNumber:_FillValue = -1 ;
  	float spatialAverage(nvars) ;
  		spatialAverage:long_name = "spatial averaging radius" ;
  		spatialAverage:units = "meter" ;
  		spatialAverage:_FillValue = 1.e+37f ;
  	int stateID(nvars) ;
  		stateID:long_name = "state variable index" ;
  		stateID:_FillValue = -1 ;
  	int surveyIndex(survey) ;
  		surveyIndex:long_name = "observation survey time indices as they appear in dateTime" ;
  		surveyIndex:_FillValue = -1 ;
  	int64 surveyTime(survey) ;
  		surveyTime:long_name = "observation survey time" ;
  		surveyTime:units = "seconds since 2019-08-27T00:00:00Z" ;
  		surveyTime:_FillValue = -2147483643LL ;
  	string variables_name(nvars) ;
  		variables_name:long_name = "observation UFO/IODA standard name" ;
  		string variables_name:_FillValue = "MISSING" ;
  	float x_grid(Location) ;
  		x_grid:long_name = "observation fractional x-grid location" ;
  		x_grid:valid_min = 0.5 ;
  		x_grid:valid_max = 559.5 ;
  		x_grid:_FillValue = 1.e+37f ;
  	float y_grid(Location) ;
  		y_grid:long_name = "observation fractional y-grid location" ;
  		y_grid:valid_min = 0.5 ;
  		y_grid:valid_max = 241.5 ;
  		y_grid:_FillValue = 1.e+37f ;
  	float z_grid(Location) ;
  		z_grid:long_name = "observation fractional z-grid location" ;
  		z_grid:valid_min = 1.f ;
  		z_grid:valid_max = 50.f ;
  		z_grid:_FillValue = 1.e+37f ;
  } // group MetaData
```
> [!NOTE]
> - Each observation is characterized by its **`location`** in space and time (**longitude**, **latitude**, **depth**, **dateTime**).
> - All the observations are assumed to be located at **RHO**-points, grid cell center (**A**-grid).
> - The data uses **single** precision (**`float`**), so there's no need for **double** precision since the observations aren't measured with that accuracy. As a result, the files will be significantly smaller.
> - Time is measured in **seconds** from the reference date. It is an **`integer`** (**int64**, see variables **dateTime**, **dateTimeAverageBegin**,  **dateTimeAverageEnd** and **surveyTime** above). You don't need to store **time** data as **double** precision, and using integers avoids **rounding errors**. The timestep in **ROMS** data assimilation is not in microseconds anyway. As a result, the file will be smaller and easier to transfer.
> - **ROMS** allows multiple **time** references. I haven't seen any benefit in using, for example, **days since 2006-01-01 00:00:00**, as we have done with our **USEC** or **ECCOFS** applications. It is prone to many rounding errors. We could use seconds from the start of the simulation year or, better yet, seconds since the data-assimilation **cycle** date to create smaller files and improve compression. It doesn't matter which reference date we choose for the observation files. **ROMS** will set it correctly!
> - Repetitive observations should have their **provenance** multiplied by **-1** so we can quickly identify them during processing. Usually, we use repetitive altimetry data that is added at different times but with different (larger) observation errors.
> - If the variables **dateTimeAverageBegin** and **dateTimeAverageEnd** are present in the **MetaData** Group, **ROMS** will apply the time-averaged **H(x)** operator for each observation location in space and time coordinates.
> - If the variable **spatialAverage** is present in the **MetaData** Group, **ROMS** will apply the area-averaged **H(x)** operator for each observation location in space and time coordinates. It is restricted to surface observations such as **ADT**, **SST**, **SSS**, and **HF-Radar** velocity.
> - The idea is to **store** observation data in a container with user-defined divisions. For example, we could have containers for **annual** observations. Then, we can create a script that extracts and generates the necessary **IODA** files for a specific data assimilation cycle. The user decides whether to save the **IODA** files. The user or the operational environment determines these protocols.

---

The **IODA-type** input and output files consist of multiple hierarchical groups that organize various fields related to observations,
**H(x)** computations, and data assimilation diagnostics. The table below summarizes all the groups (⬇️ **input file**, ⬆️ **output file**,
or ↕️ **both files**) in the native **ROMS 4D-Var** and **ROMS-JEDI** data assimilation algorithms.

| Data Group        | DA System                  |  Description           |        
|-------------------|----------------------------|------------------------|
| ↕️ **ObsError**   | **native ROMS**, **JEDI**  | Stores the error associated with each observation |
| ↕️ **ObsValue**   | **native ROMS**, **JEDI**  | Holds observational data |
| ↕️ **PreQC**      | **native ROMS**, **JEDI**  | Stores quality control information flag |
|    |    |    |
| ⬆️ **EffectiveError0** | **JEDI**              | Stores initial observation effective error after QC steps |
| ⬆️ **EffectiveError1** | **JEDI**              | Stores final observation effective error after QC steps |
| ⬆️ **EffectiveQC0**    | **JEDI**              | Stores initial QC value given by QCflags enumeration object |
| ⬆️ **EffectiveQC1**    | **JEDI**              | Stores final QC value given by QCflags enumeration object  |
| ⬆️ **ObsBias0**        | **JEDI**              | Stores information about initial/prior observation bias correction |
| ⬆️ **ObsBias1**        | **JEDI**              | Stores information about final/analysis observation bias correction |
| ⬆️ **hofx0**           | **JEDI**              | Stores first guess prior at the observation locations, **H(Xb)** operator |
| ⬆️ **hofx1**           | **JEDI**              | Stores data assimilation analysis at the observation locations, **H(Xa)** operator |
| ⬆️ **oman**            | **JEDI**              | Stores observation minus analysis, residual, **y - H(Xa)** |
| ⬆️ **ombg**            | **JEDI**              | Stores observation minus background/prior, innovation, **y - H(Xb)** |
|    |    |    |
| ⬆️ **BackgroundError** | **native ROMS**       | Stores background/prior error at the observation locations |
| ⬆️ **HofxInitial**     | **native ROMS**       | Stores first guess prior at the observation locations, **H(Xb)** operator |
| ⬆️ **HofxFinal**       | **native ROMS**       | Stores data assimilation analysis at the observation locations, **H(Xa)** operator |
| ⬆️ **Innovation**      | **native ROMS**       | Stores observation minus background/prior, **y - H(Xb)** |
| ⬆️ **Increment**       | **native ROMS**       | Stores analysis minus background/prior, **H(Xa) - H(Xb)** |
| ⬆️ **Residual**        | **native ROMS**       | Stores observation minus analysis, **y - H(Xa)** |

---

Below is an example of an **input** **HF-Radar** velocity observations **IODA** file designed for the **native ROMS 4D-Var**. This file includes. The CODAR velocities are located at a depth = -2 m and at **RHO**-points, the grid cell center. Its vector components are in the geographical EAST and North directions. The new **ROMS H(x)** operators will interpolate the model to a depth of **-2** m and apply the required variable changes for staggered C-grid locations and rotation to curvilinear coordinates.

``` c
dimensions:
	Location = 10332 ;
	nvars = 2 ;
	survey = 72 ;
variables:
	int Location(Location) ;
		Location:suggested_chunck_dim = 512 ;
		Location:_FillValue = -1 ;
	int nvars(nvars) ;
		nvars:suggested_chunck_dim = 100 ;
		nvars:_FillValue = -1 ;
	int survey(survey) ;
		survey:suggested_chunck_dim = 100 ;
		survey:_FillValue = -1 ;

// global attributes:
		:_ioda_layout = "ObsGroup" ;
		:_ioda_layout_version = 3 ;
		:odb_version = 1 ;
		:roms_grid = 279, 120, 50 ;
		:date_time = 2019082700. ;
		:datetimeReference = "2019-08-27T00:00:00Z" ;
		:description = "Native ROMS 4D-Var observations file converted to IODA" ;
		:sourceFiles = "OBS/usec6km_roms_obs_20190827.nc4" ;
		:history = "Created from Matlab script: create_ioda_obs on Wednesday - August 12, 2026 - 5:55:8.1567 PM" ;

group: MetaData {
  variables:
  	int64 dateTime(Location) ;
  		dateTime:long_name = "elapsed observation time since reference" ;
  		dateTime:units = "seconds since 2019-08-27T00:00:00Z" ;
  		dateTime:_FillValue = -2147483643LL ;
  	float depth(Location) ;
  		depth:long_name = "observation depth below sea level" ;
  		depth:units = "meter" ;
  		depth:negative = "downwards" ;
  		depth:_FillValue = 1.e+37f ;
  	float latitude(Location) ;
  		latitude:long_name = "observation latitude" ;
  		latitude:units = "degrees_north" ;
  		latitude:_FillValue = 1.e+37f ;
  	float longitude(Location) ;
  		longitude:long_name = "observation longitude" ;
  		longitude:units = "degrees_east" ;
  		longitude:_FillValue = 1.e+37f ;
  	int provenance(Location) ;
  		provenance:long_name = "observation origin identifier" ;
  		provenance:_FillValue = 0 ;
  	int sequenceNumber(Location) ;
  		sequenceNumber:long_name = "observation sequence number" ;
  		sequenceNumber:_FillValue = -1 ;
  	int stateID(nvars) ;
  		stateID:long_name = "state variable index" ;
  		stateID:_FillValue = -1 ;
  	int surveyIndex(survey) ;
  		surveyIndex:long_name = "observation survey time indices as they appear in dateTime" ;
  		surveyIndex:_FillValue = -1 ;
  	int64 surveyTime(survey) ;
  		surveyTime:long_name = "observation survey time" ;
  		surveyTime:units = "seconds since 2019-08-27T00:00:00Z" ;
  		surveyTime:_FillValue = -2147483643LL ;
  	string variables_name(nvars) ;
  		variables_name:long_name = "observation UFO/IODA standard name" ;
  		string variables_name:_FillValue = "MISSING" ;
  	float x_grid(Location) ;
  		x_grid:long_name = "observation fractional x-grid location" ;
  		x_grid:valid_min = 0.5 ;
  		x_grid:valid_max = 279.5 ;
  		x_grid:_FillValue = 1.e+37f ;
  	float y_grid(Location) ;
  		y_grid:long_name = "observation fractional y-grid location" ;
  		y_grid:valid_min = 0.5 ;
  		y_grid:valid_max = 120.5 ;
  		y_grid:_FillValue = 1.e+37f ;
  	float z_grid(Location) ;
  		z_grid:long_name = "observation fractional z-grid location" ;
  		z_grid:valid_min = 1.f ;
  		z_grid:valid_max = 50.f ;
  		z_grid:_FillValue = 1.e+37f ;
  } // group MetaData

group: ObsError {
  variables:
  	float waterZonalVelocity(Location) ;
  		waterZonalVelocity:long_name = "observation error standard deviation" ;
  		waterZonalVelocity:units = "m s-1" ;
  		waterZonalVelocity:coordinates = "longitude, latitude, depth, dateTime" ;
  		waterZonalVelocity:_FillValue = 1.e+37f ;
  	float waterMeridionalVelocity(Location) ;
  		waterMeridionalVelocity:long_name = "observation error standard deviation" ;
  		waterMeridionalVelocity:units = "m s-1" ;
  		waterMeridionalVelocity:coordinates = "longitude, latitude, depth, dateTime";
  		waterMeridionalVelocity:_FillValue = 1.e+37f ;
  } // group ObsError

group: ObsValue {
  variables:
  	float waterZonalVelocity(Location) ;
  		waterZonalVelocity:long_name = "observation value" ;
  		waterZonalVelocity:units = "m s-1" ;
  		waterZonalVelocity:coordinates = "longitude, latitude, depth, dateTime" ;
  		waterZonalVelocity:_FillValue = 1.e+37f ;
  	float waterMeridionalVelocity(Location) ;
  		waterMeridionalVelocity:long_name = "observation value" ;
  		waterMeridionalVelocity:units = "m s-1" ;
  		waterMeridionalVelocity:coordinates = "longitude, latitude, depth, dateTime";
  		waterMeridionalVelocity:_FillValue = 1.e+37f ;
  } // group ObsValue

group: PreQC {
  variables:
  	int waterZonalVelocity(Location) ;
  		waterZonalVelocity:long_name = "observation preset quality control filter identifier" ;
  		waterZonalVelocity:coordinates = "longitude, latitude, depth, dateTime" ;
  		waterZonalVelocity:_FillValue = -1 ;
  	int waterMeridionalVelocity(Location) ;
  		waterMeridionalVelocity:long_name = "observation preset quality control filter identifier" ;
  		waterMeridionalVelocity:coordinates = "longitude, latitude, depth, dateTime";
  		waterMeridionalVelocity:_FillValue = -1 ;
  } // group PreQC
}
```

---

The table below displays the names of **native ROMS 4D-Var** and **ROMS-JEDI** observations in input and output **IODA** files and their relationship to the **ROMS** control vector. In ROMS-JEDI, these variables are defined in **`obsop_name_map.yaml`**.

| Short Name  | State ID  | Standard Name                  | IODA Variable Name | 
|-------------|:---------:|--------------------------------|--------------------|
| ssh, SSH    | 1         | sea_surface_height_above_geoid | **absoluteDynamicTopography** |
| u, uocn     | 4         | eastward_sea_water_velocity    | **waterZonalVelocity** |
| v, vocn     | 5         | northward_sea_water_velocity   | **waterMeridionalVelocity** |
| sst, SST    | 6, 60     | sea_surface_temperature        | **seaSurfaceTemperature** |
| tocn, temp  | 6         | sea_water_temperature          | **waterTemperature** |
| sss, SSS    | 7, 70     | sea_surface_salinity           | **seaSurfaceSalinity** |
| socn, salt  | 7         | sea_water_salinity             | **salinity** |

Integrating sea surface height (**SSH**) into ocean models is complex because it requires specialized **H(x)** operators. The **zeta** (**𝜁**) state variable in **ROMS** represents the free surface. This variable is a time-varying, physical boundary condition at the top of the numerical grid and is influenced by waves, tides, and currents. Conversely, **SSH** is an instantaneous measurement typically obtained from satellite altimeters. This measurement is relative to a reference ellipsoid and provides essential information about the Geoid, ocean dynamics, and seawater steric effects resulting from variations in temperature and salinity (density).

The Geoid is an undulating surface that represents the level the ocean would reach if it were influenced only by Earth's gravity and rotation, without effects from currents or winds. The **SSH** can also be calculated with respect to the Geoid, referred to as Absolute Dynamic Topography (**ADT**), as shown in the diagram below.

<img width="901" height="374" alt="image" src="https://github.com/user-attachments/assets/e5a02bda-95cd-4dc7-8288-baf4b81dee2b" />

Therefore, the evolution of **𝜁(x,y,t)** represents the instantaneous **SSH**, but several corrections to altimetry data are required
to assimilate it correctly in a particular application.

In **native ROMS 4D-Var**, the Sea Level Anomaly (**SLA**) derived from altimetry represents the change in sea level after removing tidal effects. The Absolute Dynamic Topography (**ADT**) is calculated using **`ADT = MDT + SLA`**, where **MDT** stands for Mean Dynamic Topography. This value excludes tidal signals because it represents the average sea surface elevation above the Geoid.

For regional applications, such as along the U.S. East Coast, **MDT** is computed using the method described by [Levin et al., 2018](https://doi.org/10.1016/j.ocemod.2018.05.003). During the data assimilation cycle in **ROMS**, tidal forcing is incorporated as lateral boundary conditions. Previously, **ADT** tracks were repeated to create an average representing a specific area and time, as illustrated below. However, this approach was suboptimal. It has since been improved by utilizing the **`spatialAverage`**, **`dateTimeAverageBegin`**, and
**`dateTimeAverageEnd`** variables in the **IODA** observation file.