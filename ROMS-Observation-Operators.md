<img width="691" alt="image" src="https://github.com/user-attachments/assets/21cc2956-ecfa-4620-85af-de9db98bfec3">

## Introduction

The native **ROMS 4D-Var** observation file and **H(x)** operators have been refactored to use multiple hierarchical **IODA-type** enhanced **NetCDF-4** files with first-level grouping. The main objective is to create **IODA** observation files that can be utilized in both the **native ROMS 4D-Var** drivers and any **ROMS-JEDI** data assimilation algorithm. The data assimilation output is also stored in **IODA** files, organized into new groups for diagnostics and post-processing. Unlike the classic **native ROMS NetCDF** files, the input **IODA** files remain unmodified during data assimilation.

> [!IMPORTANT]
> Please use the C-preprocessing option **`IODA_OBS`** to active using multiple **IODA** observation files and associated **H(x)** operators. C-preprocessing removes the legacy, native, single classic **ROMS 4D-Var NetCDF** file processing. It is obsolete, but we keep it for backward compatibility.

The strategy is to have one or more **IODA** files for each variable in the control vector, such as **SSH**, **SST**, **SSS**, **HF radar** velocities, **temperature**, and **salinity**, as individual files in a particular data assimilation cycle. An **IODA** file could include multiple variables that represent vectors (**u**- and **v**-momentum) and spectral data with specified coordinates (**longitude**, **latitude**, **depth**, and **time**). It may also contain multiple scalar variables at precise locations, such as temperature (**T**) and salinity (**S**) profiles, or biological profiles for various ecosystem state variables. Additionally, secondary variables may be included to compute a control variable using an elaborate operator. This setup provides significant flexibility to apply time-averaged and/or area-averaged **H(x)** operators to individual observation streams, including altimetry data (**SWAP**), microwave **SST**, satellite-derived **SSS** (**SMAP**, **SMOS**), and HF radar velocity (**CODAR**).

| Altimetry ADT    | SMAP Satellite SSS  | HF-Radar Velocity |
:-----------------:|:--------------:|:---------------:
|<a href="https://github.com/user-attachments/assets/2ab9a286-49ba-46dc-9755-4a2c6ca1929e"> <img width="400" alt="ADT" src="https://github.com/user-attachments/assets/2ab9a286-49ba-46dc-9755-4a2c6ca1929e" /></a> | <a href="https://github.com/user-attachments/assets/b798eb49-76f7-4377-92b8-7564a2a5ce63"> <img width="400" alt="SSS" src="https://github.com/user-attachments/assets/b798eb49-76f7-4377-92b8-7564a2a5ce63" /></a> | <a href="https://github.com/user-attachments/assets/5052fd80-abdd-482c-ab6e-c7f652a353c9"> <img width="400" alt="CODAR" src="https://github.com/user-attachments/assets/5052fd80-abdd-482c-ab6e-c7f652a353c9" /></a> |

The processing of the observations and the application of the **H(x)** operators, which compute the model values at the observation locations, have been completely rewritten in **ROMS** using **Fortran 2003** object classes:

- **`roms_obs.F`:** Includes two **CLASS** objects, **`obs_data`** and **`obs_pool`**, that are used to manage and store the input observation data, which is only read once. It reduces I/O overhead and **MPI** communication in applications running with many processes. The **`obs_pool`** object is a vector, **pool(:)**, of **TYPE `obs_data`** observations separated by their type, source, or control vector variable.  This module can load **native** (old) or **IODA** (new) observation **NetCDF** files for data assimilation. 

- **`roms_hofx.F`:** Compute and store $\boldsymbol{\rm{H(X^{s}_{j})}}$ where superscript **s** indicates background (**s=b**) or analysis (**s=a**) state vector.  It also computes its transpose **H**<sup>**T**</sup> for adjoint kernel forcing.  It has two **CLASS** objects, **`obs_hofx`** and **`obs_hofx`**.  The commands to execute the **H(x)** operators are compact, using **`CALL hofx_run (ng, tile, model)`** and **`CALL hofx_finalize (ng, model)`**.  The **MPI** parallel exchanges occur once during the kernel's finalize phase because the **H(x)** vectors are needed only in the minimization algorithm. This substantially reduces **MPI** communication.

- **`roms_vchange.F`:** I has the CLASS **`obs_VarCha`** performs the appropriate nonlinear and linear variable changes for the **H(x)** operators. This capability was not available in legacy processing because all required variable changes were the identity operator.

---

The processing of all the observations is reported at the beginning of the data assimilation run, which facilitates checking if they are processed correctly:

``` d
  ROMS_OBS         - Processing: ../Data/OBS/wc13_obs_adt_20040103.nc4
                      Group: MetaData::dateTime                           Count = 1570
                      Group: MetaData::latitude                           Count = 1570
                      Group: MetaData::longitude                          Count = 1570
                      Group: MetaData::provenance                         Count = 1570
                      Group: MetaData::surveyIndex                        Count = 1
                      Group: MetaData::surveyTime                         Count = 1
                      Group: MetaData::x_grid                             Count = 1570
                      Group: MetaData::y_grid                             Count = 1570
                      Group: ObsError::absoluteDynamicTopography          Count = 1570   ID = 1
                      Group: ObsValue::absoluteDynamicTopography          Count = 1570   ID = 1

                    - absoluteDynamicTopography
                      (ValMin = -2.34829E-01 ValMax =  2.36913E-01 ValAvg =  2.58845E-03 CheckSum = 30899)
                      (ErrMin =  4.00000E-04 ErrMax =  3.44839E-03 ErrAvg =  4.12655E-04)
                      DateTime Range:   2004-01-07 00:00:00.00 to 2004-01-07 00:00:00.00
                      SurveyTime Range: 2004-01-07 00:00:00.00 to 2004-01-07 00:00:00.00

  ROMS_OBS         - Processing: ../Data/OBS/wc13_obs_sst_20040103.nc4
                      Group: MetaData::dateTime                           Count = 4952
                      Group: MetaData::latitude                           Count = 4952
                      Group: MetaData::longitude                          Count = 4952
                      Group: MetaData::provenance                         Count = 4952
                      Group: MetaData::surveyIndex                        Count = 4
                      Group: MetaData::surveyTime                         Count = 4
                      Group: MetaData::x_grid                             Count = 4952
                      Group: MetaData::y_grid                             Count = 4952
                      Group: ObsError::seaSurfaceTemperature              Count = 4952   ID = 6
                      Group: ObsValue::seaSurfaceTemperature              Count = 4952   ID = 6

                    - seaSurfaceTemperature
                      (ValMin =  8.13244E+00 ValMax =  1.80489E+01 ValAvg =  1.33535E+01 CheckSum = 66975)
                      (ErrMin =  1.60000E-01 ErrMax =  1.85281E+00 ErrAvg =  1.66331E-01)
                      DateTime Range:   2004-01-03 12:00:00.00 to 2004-01-06 12:00:00.00
                      SurveyTime Range: 2004-01-03 12:00:00.00 to 2004-01-06 12:00:00.00

  ROMS_OBS         - Processing: ../Data/OBS/wc13_obs_temp_20040103.nc4
                      Group: MetaData::dateTime                           Count = 168
                      Group: MetaData::depth                              Count = 168
                      Group: MetaData::latitude                           Count = 168
                      Group: MetaData::longitude                          Count = 168
                      Group: MetaData::provenance                         Count = 168
                      Group: MetaData::surveyIndex                        Count = 10
                      Group: MetaData::surveyTime                         Count = 10
                      Group: MetaData::x_grid                             Count = 168
                      Group: MetaData::y_grid                             Count = 168
                      Group: MetaData::z_grid                             Count = 168
                      Group: ObsError::waterTemperature                   Count = 168    ID = 6
                      Group: ObsValue::waterTemperature                   Count = 168    ID = 6

                    - waterTemperature
                      (ValMin =  1.83521E+00 ValMax =  1.49298E+01 ValAvg =  8.94560E+00 CheckSum = 2277)
                      (ErrMin =  1.00000E-02 ErrMax =  2.22978E+00 ErrAvg =  6.36781E-02)
                      DateTime Range:   2004-01-03 14:21:00.00 to 2004-01-06 21:00:00.00
                      SurveyTime Range: 2004-01-03 14:21:00.00 to 2004-01-06 21:00:00.00

  ROMS_OBS         - Processing: ../Data/OBS/wc13_obs_salt_20040103.nc4
                      Group: MetaData::dateTime                           Count = 125
                      Group: MetaData::depth                              Count = 125
                      Group: MetaData::latitude                           Count = 125
                      Group: MetaData::longitude                          Count = 125
                      Group: MetaData::provenance                         Count = 125
                      Group: MetaData::surveyIndex                        Count = 8
                      Group: MetaData::surveyTime                         Count = 8
                      Group: MetaData::x_grid                             Count = 125
                      Group: MetaData::y_grid                             Count = 125
                      Group: MetaData::z_grid                             Count = 125
                      Group: ObsError::salinity                           Count = 125    ID = 7
                      Group: ObsValue::salinity                           Count = 125    ID = 7

                    - salinity
                      (ValMin =  3.25035E+01 ValMax =  3.46030E+01 ValAvg =  3.36774E+01 CheckSum = 1439)
                      (ErrMin =  1.00000E-04 ErrMax =  5.04894E-02 ErrAvg =  2.68219E-03)
                      DateTime Range:   2004-01-03 14:21:00.00 to 2004-01-06 21:00:00.00
                      SurveyTime Range: 2004-01-03 14:21:00.00 to 2004-01-06 21:00:00.00

  ROMS_OBS         - Processing: ../Data/OBS/wc13_superobs_uv_codar_20040103.nc4
                      Group: MetaData::dateTime                           Count = 41
                      Group: MetaData::depth                              Count = 41
                      Group: MetaData::latitude                           Count = 41
                      Group: MetaData::longitude                          Count = 41
                      Group: MetaData::provenance                         Count = 41
                      Group: MetaData::surveyIndex                        Count = 1
                      Group: MetaData::surveyTime                         Count = 1
                      Group: MetaData::x_grid                             Count = 41
                      Group: MetaData::y_grid                             Count = 41
                      Group: MetaData::z_grid                             Count = 41
                      Group: ObsError::waterSurfaceZonalVelocity          Count = 41     ID = 4
                      Group: ObsError::waterSurfaceMeridionalVelocity     Count = 41     ID = 5
                      Group: ObsValue::waterSurfaceZonalVelocity          Count = 41     ID = 4
                      Group: ObsValue::waterSurfaceMeridionalVelocity     Count = 41     ID = 5

                    - waterSurfaceZonalVelocity
                      (ValMin = -7.32642E-02 ValMax =  2.43878E-01 ValAvg =  7.06298E-02 CheckSum = 817)
                      (ErrMin =  1.00000E-02 ErrMax =  1.00000E-02 ErrAvg =  1.00000E-02)
                      DateTime Range:   2004-01-04 06:00:00.00 to 2004-01-04 06:00:00.00
                      SurveyTime Range: 2004-01-04 06:00:00.00 to 2004-01-04 06:00:00.00
                    - waterSurfaceMeridionalVelocity
                      (ValMin = -4.72534E-02 ValMax =  5.17619E-01 ValAvg =  1.61960E-01 CheckSum = 785)
                      (ErrMin =  1.00000E-02 ErrMax =  2.45496E-02 ErrAvg =  1.04671E-02)
                      DateTime Range:   2004-01-04 06:00:00.00 to 2004-01-04 06:00:00.00
                      SurveyTime Range: 2004-01-04 06:00:00.00 to 2004-01-04 06:00:00.00

  OBS_POOL         - NC4_CLONE: creating H(x) file,    Grid 01: wc13_obs_adt_20040103_hofx.nc4
  OBS_POOL         - NC4_CLONE: creating H(x) file,    Grid 01: wc13_obs_sst_20040103_hofx.nc4
  OBS_POOL         - NC4_CLONE: creating H(x) file,    Grid 01: wc13_obs_temp_20040103_hofx.nc4
  OBS_POOL         - NC4_CLONE: creating H(x) file,    Grid 01: wc13_obs_salt_20040103_hofx.nc4
  OBS_POOL         - NC4_CLONE: creating H(x) file,    Grid 01: wc13_superobs_uv_codar_20040103_hofx.nc4
```

## IODA Observations

The Interface for Observation Data Access (**IODA**) is a standardized data assimilation format that includes input observation and output diagnostic files. The Joint Center for Satellite Data Assimilation (**JCSDA**) developed it as part of its Joint Effort for Data asimilation Integration (**JEDI**) framework to facilitate processing of various observation data streams. **IODA** files are structured as hierarchical NetCDF-4 files that use the underlying **HDF5** data model. This structure allows organization similar to subdirectories within a file.

Different groups within an **IODA** file can contain variables with the same name without conflict. This feature lets you store various data properties, including observation values, observation errors, quality control flags, model **H(x)** values, background errors, innovations, increments, residuals, and more.

---

In **IODA**, an enhanced **NetCDF-4 file** with extension **`.nc4`**, consists of several components, including: **`dimensions`**, **`dimension variables`**, **`global attributes`**, **`groups`**,  and **`group variables`**:

``` c
netcdf app_obs_xxx_yyyymmdd.nc4 {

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

group: ??? {
  variables:
    ...
  } // group ???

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
| **spatialAverage**       | native **ROMS** | Observation **spatial-averaged** radius for **H(x)** operator |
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
> - All the variables in the **MetaData Group** are organized and declared in alphabetical order.
> - All the observations are assumed to be located at **RHO**-points, grid cell center (**A**-grid).
> - The data uses **single** precision (**`float`**), so there's no need for **double** precision since the observations aren't measured with that accuracy. As a result, the files will be significantly smaller.
> - Time is measured in **seconds** from the reference date. It is an **`integer`** (**int64**, see variables **dateTime**, **dateTimeAverageBegin**,  **dateTimeAverageEnd** and **surveyTime** above). You don't need to store **time** data as **double** precision, and using integers avoids **rounding errors**. The timestep in **ROMS** data assimilation is not in microseconds anyway. As a result, the file will be smaller and easier to transfer.
> - **ROMS** allows multiple **time** references. I haven't seen any benefit in using, for example, **days since 2006-01-01 00:00:00**, as we have done with our **USEC** or **ECCOFS** applications. It is prone to many rounding errors. We could use seconds from the start of the simulation year or, better yet, seconds since the data-assimilation **cycle** date to create smaller files and improve compression. It doesn't matter which reference date we choose for the observation files. **ROMS** will set it correctly!
> - Usually the **IODA** filenames are in the form:  **`PREFIX_SOURCE_YYYYMMDD.nc4`**, where the **PREFIX** is an identifier for the application like **`eccofs3km_obs`**, **`usec6km_obs`**, **`wc13_obs`**, and so on. The **SOURCE** is a keyword for the observation type, such as **`adt`**, **`sst`**, **`sss`**, **`temp`**, **`salt`**, **`uv_codar`**, and many other observation labels. We recommend enhancing the **SOURCE** label with time- and area-averaged attributes, such as **`adt_time18_area60`** for 18-hour and 60 km averaging. Finally, **YYYYMMDD** is the start of the data assimilation cycle using **ISO 8601** guidelines for representing calendar dates (four-digit year, two-digit month, and two-digit day).
> - Repetitive observations should have their **provenance** multiplied by **-1** so we can quickly identify them during processing. Usually, we use repetitive altimetry data that is added at different times but with different (larger) observation errors. This strategy has been deprecated and replaced with time- and area-averaging **H(x)** operators.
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

Below is an example of an **input** **HF-Radar** velocity observations **IODA** file designed for the **native ROMS 4D-Var**. This file includes. The CODAR velocities are located at a depth of -2 m and at **RHO**-points (the grid cell center). Its vector components are in the geographical EAST and North directions. The new **ROMS H(x)** operators will interpolate the model to a depth of **-2** m and apply the required variable changes for staggered C-grid locations and rotation to curvilinear coordinates.

``` c
usec6km_obs_uv_codar_20190830.nc4 {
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

> [!CAUTION]
> In **IODA**, the observation error is represented by its **standard deviation** and has the same units as the **observation value**. Contrarily, in the legacy **native ROMS 4D-Var** file, the **observation error** is expressed as **variance** with squared units.
---

The table below displays the names of **native ROMS 4D-Var** and **ROMS-JEDI** observations in input and output **IODA** files and their relationship to the **ROMS** control vector. In **ROMS-JEDI**, these variables are defined in **`obsop_name_map.yaml`**.

| Short Name  | State ID  | Standard Name                  | IODA Variable Name | 
|-------------|:---------:|--------------------------------|--------------------|
| ssh, SSH    | 1         | sea_surface_height_above_geoid | **absoluteDynamicTopography** |
| u, uocn     | 4         | eastward_sea_water_velocity    | **waterZonalVelocity** |
| v, vocn     | 5         | northward_sea_water_velocity   | **waterMeridionalVelocity** |
| sst, SST    | 6, 60     | sea_surface_temperature        | **seaSurfaceTemperature** |
| tocn, temp  | 6         | sea_water_temperature          | **waterTemperature** |
| sss, SSS    | 7, 70     | sea_surface_salinity           | **seaSurfaceSalinity** |
| socn, salt  | 7         | sea_water_salinity             | **salinity** |

Integrating sea surface height (**SSH**) into ocean models is complex because it requires specialized processing operators. The **zeta** (**𝜁**) state variable in **ROMS** represents the free surface. This variable is a time-varying, physical boundary condition at the top of the numerical grid and is influenced by waves, tides, and currents. Conversely, **SSH** is an instantaneous measurement typically obtained from satellite altimeters. This measurement is relative to a reference ellipsoid and provides essential information about the Geoid, ocean dynamics, and seawater steric effects resulting from variations in temperature and salinity (density).

The Geoid is an undulating surface that represents the level the ocean would reach if it were influenced only by Earth's gravity and rotation, without effects from currents or winds. The **SSH** can also be calculated with respect to the Geoid, referred to as Absolute Dynamic Topography (**ADT**), as shown in the diagram below.

<img width="901" height="374" alt="image" src="https://github.com/user-attachments/assets/e5a02bda-95cd-4dc7-8288-baf4b81dee2b" />

Therefore, the evolution of **𝜁(x,y,t)** represents the instantaneous **SSH**, but several corrections to altimetry data are required
to assimilate it correctly in a particular application.

In **native ROMS 4D-Var**, the Sea Level Anomaly (**SLA**) derived from altimetry represents the change in sea level after removing tidal effects. The Absolute Dynamic Topography (**ADT**) is calculated using **`ADT = MDT + SLA`**, where **MDT** stands for Mean Dynamic Topography. This value excludes tidal signals because it represents the average sea surface elevation above the Geoid.

For regional applications, such as along the U.S. East Coast, **MDT** is computed using the method described by [Levin et al., 2018](https://doi.org/10.1016/j.ocemod.2018.05.003). During the data assimilation cycle in **ROMS**, tidal forcing is incorporated as lateral boundary conditions. Previously, **ADT** tracks were repeated to create an average representing a specific area and time, as illustrated below. However, this approach was suboptimal. It has since been improved by utilizing the **`spatialAverage`**, **`dateTimeAverageBegin`**, and
**`dateTimeAverageEnd`** variables in the **IODA** observation file.

<a href="https://github.com/user-attachments/assets/68cfff8f-f507-4413-b2d5-048e301daddb"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/68cfff8f-f507-4413-b2d5-048e301daddb" /></a>

## Native to IODA Conversion

The Matlab scripts **create_ioda_obs.m**, **ioda_metadata.m**, and **roms2ioda.m**, among others in this directory,
can be used to convert a single **native ROMS 4D-Var** classic **NetCDF** observations file into multiple **IODA-type**
enhanced **NetCDF-4** files.

> [!IMPORTANT]
> The Matlab script **roms2ioda** relies on several additional functions, including **get_roms_grid**, **obs_k2z**, and **obs_read**,
> which are part of the official [ROMS MATLAB repository](https://github.com/myroms/roms_matlab). To avoid redundancy, these secondary
> functions are not included in this directory. However, you can find all the necessary scripts in the subdirectory **ioda** within the
> official repository, available [here](https://github.com/myroms/roms_matlab/tree/main/ioda). We recommend using the official **ROMS** MATLAB
> repository, as the functions needed for the conversion will be automatically included in your **MATLAB** path when you launch the application.
 
To convert from **native** format to **IODA** files, follow these steps: 

1. Use the Matlab script **`ioda_metadata.m`** to set up the **IODA** metadata structure, denoted as **M**. This
  structure should contain information regarding the **NetCDF-4** names of the data assimilation control variables
  (**ioda_vname**), the standard name (**standard_name**), the area-averaged parameter (**half_length**, in kilometers),
  and the time-averaged parameter (**time_window**, in hours). Initially, the averaging parameters are empty.

  ``` c
>> M=ioda_metadata(true);
 
IODA NetCDF-4 file Metadata Structure:
 
             name: 'SSH'
      half_length: []
      time_window: []
       ioda_vname: 'absoluteDynamicTopography'
    standard_name: 'absolute_dynamic_topography'

             name: 'SST'
      half_length: []
      time_window: []
       ioda_vname: 'seaSurfaceTemperature'
    standard_name: 'sea_surface_temperature'

             name: 'SSS'
      half_length: []
      time_window: []
       ioda_vname: 'seaSurfaceSalinity'
    standard_name: 'sea_surface_salinity'

             name: 'uv_CODAR'
      half_length: []
      time_window: []
       ioda_vname: {'waterZonalVelocity'  'waterMeridionalVelocity'}
    standard_name: {1×2 cell}

             name: 'ptemp'
      half_length: []
      time_window: []
       ioda_vname: 'waterPotentialTemperature'
    standard_name: 'sea_water_potential_temperature'

             name: 'temp'
      half_length: []
      time_window: []
       ioda_vname: 'waterTemperature'
    standard_name: 'sea_water_temperature'

             name: 'salt'
      half_length: []
      time_window: []
       ioda_vname: 'salinity'
    standard_name: 'sea_water_salinity'
```
2. Set area-averaged and/or time-averaged parameters for specific variables if appropriate. If these operators
   are not required, you can skip this step. For example, to set the area-averaged and time-averaged scales for
   **SSH** and time-averaging for **uv_CODAR**, use:
``` c
>> M(strcmp({M.name}, 'SSH')).half_length = 30;         % 30 km scale, effective scale 60 km
>> M(strcmp({M.name}, 'SSH')).time_window = 36;         % 36 hours averaging

>> M(strcmp({M.name}, 'SSS')).half_length = 40;         % 40 km scale, effective scale 80 km
>> M(strcmp({M.name}, 'SSS')).time_window = 24;         % 24 hours averaging

>> M(strcmp({M.name}, 'uv_CODAR')).time_window = 24;    % 24 hours averaging
```
3. To check the final values of the **M** structure, use the intrinsic Matlab function **`struct2table`**:
``` d
>> disp(struct2table(M))

        name        half_length     time_window              ioda_vname                         standard_name           
    ____________    ____________    ____________    _____________________________    ___________________________________

    {'SSH'     }    {[      30]}    {[      36]}    {'absoluteDynamicTopography'}    {'absolute_dynamic_topography'    }
    {'SST'     }    {0×0 double}    {0×0 double}    {'seaSurfaceTemperature'    }    {'sea_surface_temperature'        }
    {'SSS'     }    {0×0 double}    {0×0 double}    {'seaSurfaceSalinity'       }    {'sea_surface_salinity'           }
    {'uv_CODAR'}    {0×0 double}    {[      24]}    {1×2 cell                   }    {1×2 cell                         }
    {'ptemp'   }    {0×0 double}    {0×0 double}    {'waterPotentialTemperature'}    {'sea_water_potential_temperature'}
    {'temp'    }    {0×0 double}    {0×0 double}    {'waterTemperature'         }    {'sea_water_temperature'          }
    {'salt'    }    {0×0 double}    {0×0 double}    {'salinity'                 }    {'sea_water_salinity'             }
```
4. Execute the **`roms2ioda.m`** script to convert from **native** to multiple **IODA** files:

``` c
>> ObsData = 'USEC/Data/OBS/usec3km_roms_obs_20190827.nc';     % single native classic NetCDF file 
>> HisName = 'USEC/Forward/usec3km_roms_his_20190827.nc';      % ROMS history NetCDF for geometry information

>> roms2ioda(ObsData, HisName, 'usec3km', '20190827', M);

    <> ROMS-to-IODA, Data Assimlation Cycle from 27-Aug-2019 00:00:00 to 30-Aug-2019 00:00:00 <>
 
    * Processing SSH: usec3km_adt_20190827.nc4, (nlocs = 1451)
      Area averaging half-length = 30000 m
      Time averaging window = 36 hours
        ( Min: 26-Aug-2019 08:10:45, Max: 30-Aug-2019 14:17:30 )
      Creating observations file:  usec3km_adt_20190827.nc4
      Writing  observations file:  usec3km_adt_20190827.nc4
 
    * Processing SST: usec3km_sst_20190827.nc4, (nlocs = 178586)
      Creating observations file:  usec3km_sst_20190827.nc4
      Writing  observations file:  usec3km_sst_20190827.nc4
 
    * Processing SSS: usec3km_sss_20190827.nc4, (nlocs = 6246)
      Area averaging half-length = 40000 m
      Time averaging window = 24 hours
        ( Min: 26-Aug-2019 13:02:45, Max: 30-Aug-2019 10:32:19 )
      Creating observations file:  usec3km_sss_20190827.nc4
      Writing  observations file:  usec3km_sss_20190827.nc4
 
    * Processing sub-surface insitu temperature: usec3km_temp_20190827.nc4, (nlocs = 8274)
      Creating observations file:  usec3km_temp_20190827.nc4
      Writing  observations file:  usec3km_temp_20190827.nc4
 
    * Processing sub-surface potential temperature: usec3km_ptemp_20190827.nc4, (nlocs = 8274)
      Creating observations file:  usec3km_ptemp_20190827.nc4
      Writing  observations file:  usec3km_ptemp_20190827.nc4
 
    * Processing sub-surface salinity: usec3km_salt_20190827.nc4, (nlocs = 8342)
      Creating observations file:  usec3km_salt_20190827.nc4
      Writing  observations file:  usec3km_salt_20190827.nc4
 
    * Processing HF Radar velocities (CODAR): usec3km_uv_codar_20190827.nc4, (nlocs = 10687)
      Time averaging window = 24 hours
        ( Min: 26-Aug-2019 12:00:00, Max: 30-Aug-2019 10:56:19 )
      Creating observations file:  usec3km_uv_codar_20190827.nc4
      Writing  observations file:  usec3km_uv_codar_20190827.nc4
```
5. Check the output **IODA NetCDF-4** to ensure that averaging parameters, if any, are correct.
``` c
% ncdump -tv dateTimeAverageBegin,dateTimeAverageEnd,spatialAverage usec3_adt_20190827.nc4

group: MetaData {
  variables:
    ...
  	int64 dateTimeAverageBegin(timeWindow) ;
  		dateTimeAverageBegin:long_name = "start of time averaging filter" ;
  		dateTimeAverageBegin:units = "seconds since 2019-08-27T00:00:00Z" ;
  	int64 dateTimeAverageEnd(timeWindow) ;
  		dateTimeAverageEnd:long_name = "end of time averaging filter" ;
  		dateTimeAverageEnd:units = "seconds since 2019-08-27T00:00:00Z" ;
    ...
  	float spatialAverage(nvars) ;
  		spatialAverage:long_name = "half-length of spatial averaging filter" ;
  		spatialAverage:units = "meter" ;
    ...

  data:

   dateTimeAverageBegin = "2019-08-26 08:10:45", "2019-08-26 08:10:45",
      "2019-08-26 08:10:45", "2019-08-26 08:10:45", "2019-08-26 08:10:45",
      "2019-08-26 08:10:45", "2019-08-26 08:10:45", "2019-08-26 08:10:45",
      ...

   dateTimeAverageEnd = "2019-08-27 20:10:45", "2019-08-27 20:10:45",
      "2019-08-27 20:10:45", "2019-08-27 20:10:45", "2019-08-27 20:10:45",
      "2019-08-27 20:10:45", "2019-08-27 20:10:45", "2019-08-27 20:10:45",
      ...

   spatialAverage = 30000 ;

  } // group MetaData
```

  and

``` c
% ncdump -tv dateTimeAverageBegin,dateTimeAverageEnd usec3_uv_codar_20190827.nc4

group: MetaData {
  variables:
    ...
  	int64 dateTimeAverageBegin(Location) ;
  		dateTimeAverageBegin:long_name = "start of time averaging filter" ;
  		dateTimeAverageBegin:units = "seconds since 2019-08-27T00:00:00Z" ;
  	int64 dateTimeAverageEnd(Location) ;
  		dateTimeAverageEnd:long_name = "end of time averaging filter" ;
  		dateTimeAverageEnd:units = "seconds since 2019-08-27T00:00:00Z" ;
  	 ...
  data:

   dateTimeAverageBegin = "2019-08-26 12", "2019-08-26 12", "2019-08-26 12",
      "2019-08-26 12", "2019-08-26 12", "2019-08-26 12", "2019-08-26 12",
      "2019-08-26 12", "2019-08-26 12", "2019-08-26 12", "2019-08-26 12",
      ...

   dateTimeAverageEnd = "2019-08-27 12", "2019-08-27 12", "2019-08-27 12",
      "2019-08-27 12", "2019-08-27 12", "2019-08-27 12", "2019-08-27 12",
      "2019-08-27 12", "2019-08-27 12", "2019-08-27 12", "2019-08-27 12",
      ...

 } // group MetaData
```

## Matlab Script roms2ioda.m

The documentation and instructions for the **`roms2ioda.m`** script is as follows:

``` js
% ROMS2IODA:  Converts ROMS observation NetCDF to IODA NetCDF4 files
%
% roms2ioda(ObsData, HisName, prefix, suffix, M)
%
% This function converts a ROMS 4D-Var observation NetCDF file into several
% IODA NetCDF files. One file per observation type is usually the way that
% the JEDI/UFO observation operator requires. Output files are of the form:
%
%                        prefix_obstype_suffix.nc4
%
% For example:           wc13_sst_20040103.nc4
%
% The area-averaged and time-averaged values will be used in ROMS H(x)
% computations with area-averaged and/or time-averaged filters.
%
% On Input:
%
%    ObsData     ROMS standard 4D-Var observation NetCDF filename (string)
%             or ROMS observation data structure (struct)
%
%    HisName     ROMS application history NetCDF filename (string)
%
%    prefix      Output file prefix associated with application (string)
%
%    suffix      Output file suffix associated with date and time, use
%                  YYYYMMDD or YYYYMMDDhh (numeric or string).
%
%                  NOTICE that the time of the output observations is
%                  converted to 'seconds since' time of suffix.
%
%                  For example, if suffix =  20040103  or
%                                  suffix = '20040103' then
%
%                  int64 dateTime(Location);
%                  dateTime:units = "seconds since 2004-01-03T00:00:00Z";
%
%                  Therefore, the input and output times of the observations
%                  may have different time references!
%
%    M           IODA enhanced NetCDF-4 file Metadata structure
%                  (struct array) computed with "ioda_metadat.m"
%
%                  M(:).name           variable short name
%                  M(:).half_length    area-averaged half-length (km) scale
%                  M(:).time_window    time-averaged window (hours)
%                  M(:).ioda_vname     IODA NetCDF-4 variable name
%                  M(:).standard_name  variable standard name
%
% USAGE:
% *****
%
%   Example to convert single WC13 native ROMS 4D-Var observation file
%   into multiple IODA-type files that can be used in native ROMS
%   and ROMS-JEDI data assimilation algorithms, like:
%
%     wc13_adt_20040103.nc4
%     wc13_sst_20040103.nc4
%     wc13_salt_20040103.nc4
%     wc13_temp_20040103.nc4
%
%   (1) Set IODA NetCDF-4 file metadata structure, S:
%
%       M = ioda_metadata(true);
%
%   (2) If applicable, set area-averaged and time-averaged parameters
%       for specialized H(x) operators. If not, you can skip this step.
%
%       M(strcmp({M.name}, 'SSH')).half_length = 30;             % km
%       M(strcmp({M.name}, 'SSH')).time_window = 36;             % hours
%
%       M(strcmp({M.name}, 'SSS')).half_length = 40;             % km
%       M(strcmp({M.name}, 'SSS')).time_window = 24;             % hours
%
%       M(strcmp({M.name}, 'uv_CODAR')).time_window = 24;        % hours
%
%   (3) Convert a single native file into multiple IODA-type files:
%
%       ObsData = 'WC13/Data/wc13_obs_20040103.nc';
%       HisName = 'WC13/Forward/r06/wc13_roms_his_20040103.nc';
%
%       roms2ioda(ObsData, HisName, 'wc13', '20040103', M)
%
% Dependencies:
%
%                create_ioda_obs.m
%                get_roms_grid.m
%                ioda_metadata.m
%                obs_k2z.m
%                obs_read.m
```
