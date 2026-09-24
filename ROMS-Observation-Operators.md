<img width="691" alt="image" src="https://github.com/user-attachments/assets/21cc2956-ecfa-4620-85af-de9db98bfec3">

## Introduction

The native **ROMS 4D-Var** observation file and **H(x)** operators have been refactored to use multiple hierarchical **IODA-type** enhanced **NetCDF-4** files with first-level grouping. The main objective is to create **IODA** observation files that can be utilized in both the **native ROMS 4D-Var** drivers and any **ROMS-JEDI** data assimilation algorithm. The data assimilation output is also stored in **IODA** files, organized into new groups for diagnostics and post-processing. Unlike the classic **native ROMS NetCDF** files, the input **IODA** files remain unmodified during data assimilation. Eventually, the single **native ROMS 4D-Var** file will be deprecated.

The strategy is to have one or more **IODA** files for each variable in the control vector, such as **SSH**, **SST**, **SSS**, **HF radar** velocities, **temperature**, and **salinity**, as individual files in a particular data assimilation cycle. A file can include multiple variables that represent vectors (**u**- and **v**-momentum) and spectral data with specified coordinates (**longitude**, **latitude**, **depth**, and **time**). It may also contain multiple scalar variables at precise locations, such as temperature (**T**) and salinity (**S**) profiles, or biological profiles for various ecosystem state variables. Additionally, secondary variables may be included to compute a control variable using an elaborate operator. This setup provides significant flexibility to apply time-averaged and/or area-averaged **H(x)** operators to individual observation streams, including altimetry data (**SWAP**), microwave **SST**, satellite-derived **SSS** (**SMAP**, **SMOS**), and HF radar velocity (**CODAR**).

| Altimetry ADT    | SMAP Satellite SSS  | HF-Radar Velocity |
:-----------------:|:--------------:|:---------------:
|<a href="https://github.com/user-attachments/assets/2ab9a286-49ba-46dc-9755-4a2c6ca1929e"> <img width="400" alt="ADT" src="https://github.com/user-attachments/assets/2ab9a286-49ba-46dc-9755-4a2c6ca1929e" /></a> | <a href="https://github.com/user-attachments/assets/b798eb49-76f7-4377-92b8-7564a2a5ce63"> <img width="400" alt="SSS" src="https://github.com/user-attachments/assets/b798eb49-76f7-4377-92b8-7564a2a5ce63" /></a> | <a href="https://github.com/user-attachments/assets/5052fd80-abdd-482c-ab6e-c7f652a353c9"> <img width="400" alt="CODAR" src="https://github.com/user-attachments/assets/5052fd80-abdd-482c-ab6e-c7f652a353c9" /></a> |

## IODA Observations

The Interface for Observation Data Access (**IODA**) is a standardized data assimilation format that includes input observation and output diagnostic files. The Joint Center for Satellite Data Assimilation (**JCSDA**) developed it as part of its Joint Effort for Data asimilation Integration (**JEDI**) framework to facilitate processing of various observation data streams. **IODA** files are structured as hierarchical NetCDF-4 files that use the underlying **HDF5** data model. This structure allows organization similar to subdirectories within a file.

Different groups within an **IODA** file can contain variables with the same name without conflict. This feature lets you store various data properties, including observation values, observation errors, quality control flags, model **H(x)** values, background errors, innovations, increments, residuals, and more.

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
The **MetaData** Group contains variables that describe each observation's multidimensional coordinates and other characteristics. This group is the top level of the hierarchical structure in the **IODA** file. Additional variables provide unique functionalities in native **ROMS 4D-Var** and **ROMS-JEDI** applications without impacting their compatibility with the general **JEDI** building blocks.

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

Here is an example of the **MetaData** schema demonstrating the current group variables. The design is expandable, allowing additional variables to be added as necessary for new observational data streams and complex **H(x)** operators.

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
> - The data uses **single** precision (**`float`**), so there’s no need for **double** precision since the observations aren't measured with that accuracy. As a result, the files will be significantly smaller.
> - Time is measured in **seconds** from the reference date. It is an **`integer`** (**int64**, see variables **dateTime**, **dateTimeAverageBegin**,  **dateTimeAverageEnd** and **surveyTime** above). You don't need to store **time** data as **double** precision, and using integers avoids **rounding errors**. The timestep in **ROMS** data assimilation is not in microseconds anyway. As a result, the file will be smaller and easier to transfer.
> - **ROMS** allows multiple **time** references. I haven’t seen any benefit in using, for example, **days since 2006-01-01 00:00:00**, as we have done with our **USEC** or **ECCOFS** applications. It is prone to many rounding errors. We could use seconds from the start of the simulation year or, better yet, seconds since the data-assimilation **cycle** date to create smaller files and improve compression. It doesn’t matter which reference date we choose for the observation files. **ROMS** will set it at the correct time!
> - Repetitive observations should have their **provenance** multiplied by **-1** so we can quickly identify them during processing. Usually, we use repetitive altimetry data that is added at different times but with different (larger) observation errors.
> - If the variables **dateTimeAverageBegin** and **dateTimeAverageEnd** are present in the **MetaData** Group, **ROMS** will apply the time-averaged **H(x)** operator for each observation location in space and time coordinates.
> - If the variable **spatialAverage** is present in the **MetaData** Group, **ROMS** will apply the area-averaged **H(x)** operator for each observation location in space and time coordinates. It is restricted to surface observations such as **ADT**, **SST**, **SSS**, and **HF-Radar** velocity.
> - The idea is to **store** observation data in a container with user-defined divisions. For example, we could have containers for **annual** observations. Then, we can create a script that extracts and generates the necessary **IODA** files for a specific data assimilation cycle. The user decides whether to save the **IODA** files. The user or the operational environment determines these protocols.