
## Split Mixed-Precision 4D-Var

The split **4D-Var** scheme allows mixed-resolution applications in which the **`background and analysis phases`** are run at a higher resolution (**outer** loops) than the **`increment phase`** doing the minimization (**inner** loops) with the tangent linear model (**TLM**) and adjoint model (**ADM**) kernels.

- The coarse grid trajectory used to linearize the **TLM** and **ADM** kernels in the **inner** loops is extracted by a factor of two **decimation** using the CPP option **`GRID_EXTRACT`** when running the higher-resolution **background** phase.
- The **mixed resolution** algorithm improves this application's computational efficiency by over **88** percent compared to the 3km non-splitted **4D-Var** in double precision. 
- In some cases, **mixed-precision** outer loops (**double**) and inner loops (**single**) are possible but **not recommended** because they affect the stability of the tangent linear and adjoint trajectories. It improves the efficiency by an additional **3** percent. However, stability of the solution takes precedence.
- Both input and output files are processed with the **PIO-NetCDF** library, accelerating the computations.
- Grid decimation is only possible if the parent grid size satisfies **MOD(Lm+1, 2) = 0** and **MOD(Mm+1, 2) = 0**. Please check https://github.com/myroms/roms/pull/32 for more information. Currently, we only support **ExtractFlag=2** for decimation in the **mixed-resolution** split **4D-Var** scheme because the land/sea masking complicates extraction at larger factors.
- The **coarse-to-fine** increments interpolation is done **level-by-level** in new **ROMS** modules **roms_interp.F** and **state_regrid.F**, which uses Fortran 2003 **CLASS** objects. It is very efficient in parallel.
- A new CPP option **`SPLIT_EXECUTABLE`** is added to avoid allocation of the control vectors and adjoint state arrays to save computer memory in the computation of the high-resolution **background** and **analysis** phases, which may limit running larger applications because they do not fit into computer memory.
- A new generic script, **script submit_split_rbl4dvar.sh**, is provided to run the split **4D-Var** data assimilation system. 
Configuring the system is tricky; the devil is in the details, which require full attention! It is recommended for users with experience in **4D-Var** and not for novice users learning variational data assimilation.
- The **mixed precision** requires two **ROMS** executables: **romsM_nl** (outer loops) and **romsM_da** (inner loops). Special build scripts, **build_splt.csh** and **build_split.sh** are provided to generate the excutables:
  - To create the **romsM_nl** executable, use:
  `build_split.sh -nl -pio -j 10`
  - To create the **romsM_da** executable, use:
  `build_split.sh -da -pio -j 10`
- The **ROMS** standard input files **roms_nl.in** and **roms_da.in** are created from the **template** scripts.

- The split sheme facilitates running **ROMS 4D-Var** data assimilation cycles more efficiently. Here is an efficiency table from a desktop Linux box (16 CPUs and 1 GPU with 384 CUDA cores, NVIDIA) on **12** CPUs with a **3x4** partition. I compiled with **ifort** using Spack-Stack 1.9.

  <img width="940" alt="image" src="https://github.com/user-attachments/assets/aaf2ba95-1378-4636-a135-360dc3186c71" />

- A test case is provided for a regional application of the U.S. East Coast (**USEC**), where the outer loops are run at 3km grid resolution (**561x243x50**) resolution (**CFF-USEC3**). In contrast, the inner loops (**Increment** phase) are run at a coarser 6km grid (**281x122x50**) resolution to accelerate the computations. For detailed information and Instructions about the **mixed-resolution 4D-Var test**, please check the provided test case:

  https://github.com/myroms/roms_test/blob/main/USEC/RBL4DVAR_mixres/Readme.md

  The **USEC** test case shows that 3km and 6km resolution increments are indistinguishable. The figures below show the increments for the **4D-Var Cycle 1**, Aug 27 - Aug 30, 2019, **ERA-5** forcing case. From top to bottom, there are 3km and 6km increments for free surface, potential temperature, salinity, u-velocity, and v-velocity at 20m depth.

| 3km Increments at z=20m         | 6km Increments at z=20m  |
:--------------------------------:|:-------------------------------:
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/2c26ba6e-7eb7-4832-97c5-c39453f18d2a"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/41323bdc-07c4-4b47-b519-34b2915bdb9f"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/438e95fc-fda0-4e62-b1a0-1ebccab4bd23"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/85a10cc8-7d44-478e-a9bf-5bdde1463d31"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/d9e73c5c-f9e9-4be0-a9c3-19f57eeb4f30"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/51f71eb5-efb5-4b11-a3b4-371307ae1b3b"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/5aee07da-4208-4902-8043-bd8baac52688"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/c4b536e7-82e5-4fad-bbef-b3d5b40c4c51"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/4d060d05-04fe-4990-9cb0-7678fe795bdf"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/98eb5d34-4b6c-4f53-9b6c-f249dd1d2f1d"> |

Similarly, the 3km and 6km increments for free surface, potential temperature, salinity, u-velocity, and v-velocity at 50m depth are indistinguishable, illustrating the robustness of the **mixed-resolution 4D-Var** in the **USEC** application in a highly dynamically active region that includes the Gulf Stream.

| 3km Increments at z=50m        | 6km Increments at z=50m       |
:-------------------------------:|:-------------------------------:
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/2c26ba6e-7eb7-4832-97c5-c39453f18d2a"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/41323bdc-07c4-4b47-b519-34b2915bdb9f"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/6d2051e0-78ad-429f-ae31-ced2b453ab66"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/3d8e88de-a715-444d-81da-0157d3853234"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/46b95138-af83-43d2-a0c4-f7e36c1965b2"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/28721c28-0aed-4914-918f-3c07eb07edbb"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/7cf57d48-4cb7-4fb4-a446-16a060d772d4"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/0cd54638-18db-40e5-8af2-29d560fd0036"> |
|<img width="400" alt="image" src="https://github.com/user-attachments/assets/77dbc635-f10e-4d91-8d85-b97e2d8c5fc1"> | <img width="400" alt="image" src="https://github.com/user-attachments/assets/c428395c-2012-4113-a932-12f5ec698bd6"> |