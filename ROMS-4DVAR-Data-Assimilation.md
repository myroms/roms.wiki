<img width="691" alt="image" src="https://github.com/user-attachments/assets/21cc2956-ecfa-4620-85af-de9db98bfec3">

## Background-Error Covariance Modeling

The background-error covariance matrix **B**, associated with the control vector in data assimilation, is computationally prohibitive to calculate and store. However, direct access to the entire matrix is unnecessary, as its spreading and smoothing effects can be effectively simulated using spatial convolution operators. In **ROMS**, the **B** matrix is factorized according to Weaver and Courtier (2001) as follows:

$$ \boldsymbol{B = K_{b} \Sigma C \Sigma{^T} {K_{b}}^{T}} $$

Here, $\boldsymbol{K_b}$ represents the balanced components of the background error, $\boldsymbol{\Sigma}$ denotes the diagonal matrix of standard deviations, and $\boldsymbol{C}$ is the correlation matrix.

Spreading is commonly modeled using pseudo-diffusion operators in the spatial correlation space, as outlined by Weaver and Coutier (2001), Weaver and Mirouze (2013), and Weaver et al. (2016, 2018). In these models, the diffusion coefficient, $\kappa$, is proportional to the square of the correlation length scale, $L^2$, as follows:

$$ {\delta\eta\over\delta{s}} - \nabla(\kappa\nabla\eta) = 0$$

In this equation, $s$ denotes a dimensionless pseudo-time and $\kappa > 0$ is a diffusion coefficient with units of length squared (Daley, 1992). According to Weaver and Mirouze (2013), **explicit** solutions approximate Gaussian correlation functions, whereas **implicit** solutions encompass a wider class of Matérn correlation functions, described by: 

$$ C_{d}(r) = {{2^{1-\nu}}\over{\Gamma(\nu)}} {\left({{r}\over{L}}\right)^{\nu}} {K_{\nu}} \left({{r}\over{L}}\right) $$

where $L$ is a length scale parameter, $\Gamma(\nu)$ is a gamma function, $K_{\nu}$ is the modified Bessel function of the
2nd kind of order $\nu$, and $r$ is the distance between two points.  The discretized two-dimensional, **implicit** diffusion equation after $M$ iterations is expressed as:

$$ {\eta(x,y,0)} = {{\left( 1 - \nabla\kappa\nabla\right)}^{M}} {\eta(x,y,M)} $$

The solutions are related to the Matérn function by $M = \nu + d/2$, where $d$ denotes the spatial dimension, with $d=2$ in the two-dimensional case and $\kappa = {L^2}$.  The Daley (1992) length scale, $D = {\left( -d /{\nabla^2} {C_d} {|_{r=0}}\right) ^{1/2}}$, is commonly used to characterize the scale of the correlation function. For **isotropic** correlation functions (where $\kappa$ is constant), ${D^2} = (2M-d-2)\kappa$ establishes the relationship between the Daley length scale and the scale factor $L = {\kappa^{1/2}}$.  For **anisotropic** correlations, $\boldsymbol{\kappa}$ is a diffusion tensor, and a Daley tensor $\boldsymbol{D}$ is defined as $\boldsymbol{D} = (2M-d-2) \boldsymbol{\kappa}$, with the elements of $\boldsymbol{D}$ representing squared length scales.

A square root factorization of the correlation matrix $\boldsymbol{C}$ is employed to maintain symmetry despite rounding errors,

$$ \boldsymbol{ C = \Lambda {\mathcal{L}^{1/2}} {W^{-1}} {\mathcal{L}^{T/2}} \Lambda } $$

In this context, $\boldsymbol{\Lambda}$ is a diagonal matrix of the normalization factors ensuring that $\boldsymbol{C}$ ranges $\pm 1$, $\boldsymbol{\mathcal{L}}$ represents the matrix obtained by solving the linearized diffusion operator, and $\boldsymbol{W}$ is a diagonal matrix corresponding to the grid cell area or volume. For two-dimensional correlation functions in **ROMS**, $M$ must be **even** and **greater** than two, due to square-root convolutions that iterate for only **half** $M$ steps in the tangent linear $\boldsymbol{\mathcal{L}^{1/2}}$ and adjoint $\boldsymbol{\mathcal{L}^{T/2}}$ diffusion operators. For $M\geq 10$, the correlation function approaches a Gaussian (asymptotic limit) and matches the **explicit** solution of the diffusion equation, which is the current default model for **B** in **ROMS**.

Within **ROMS**, **B** can be represented using either a multi-scale or a mono-scale approach. The multi-scale formulation expresses **B** as a linear combination of distinct spatial scales, enabling the representation of both broad structures and fine-scale features, and reducing scale aliasing in the data assimilation cost function (Weaver et al., 2016). In contrast, the mono-scale formulation employs a single scale. The multi-scale approach employs an **implicit** horizontal pseudo-diffusion operator, implemented via a Lanczos formulation of the Conjugate Gradient (**CG**) and Chebyshev Iterations (**CI**) solvers, whereas the mono-scale default method employs an **explicit** horizontal algorithm. The **CG** solver computes the Ritz extrema eigenvalues required by the **CI** algorithm, which remain invariant for a fixed application grid and a given value of $\kappa$. Consequently, estimates can be precomputed and stored. The **CG** algorithm is initialized with random vectors when computing the computationally intensive normalization factors, $\boldsymbol{\Lambda}$. Error correlations are treated as separable in the horizontal and vertical directions. The vertical diffusion operator remains **implicit** in both approaches. The multi-scale algorithm is activated using the **MULTI_SCALE_B** option.

The multi-scale concept, represented as $\boldsymbol{B = \sum_{i}^{ns} {W_i} {B_i}}$, involves a weighted sum of $\boldsymbol{B_i}$ values across multiple $\boldsymbol{ns}$ scales. In practice, two or more different scales are combined. The weight coefficients are required to sum to unity, $\boldsymbol{\sum_{i}^{ns} {W_i}= 1}$.

An advantage of the implicit, horizontal multi-scale operator is its ability to accommodate spatially varying correlation length scales for the $\kappa$-diffusion coefficient tensor. A horizontal map of isotropic or anisotropic correlations can be specified and imported from an input NetCDF file when the **NONUNIFORM_SCALES** option is activated.

The figure below shows a map of the first baroclinic Rossby radius for the **WC13** application, with a minimum value of 30 km determined by the grid resolution. The spatially varying Rossby radius serves as the horizontally varying correlation scales.

<p align="center">
<a href="https://github.com/user-attachments/assets/c72c774e-9b92-4fd7-ac24-ec342c3c9971">
  <img width=50% height=50% alt="temp_Bcorr_RR" src="https://github.com/user-attachments/assets/c72c774e-9b92-4fd7-ac24-ec342c3c9971" />
</a>
</p>

For details on computing the $\boldsymbol{\Lambda}$ normalization factors used to model the background-error covariance matrix, please refer to the [WC13 Unit Test example](https://github.com/myroms/roms_test/tree/main/WC13/Normalization). Calculating $\boldsymbol{\Lambda}$ is computationally intensive, but these factors remain constant for a fixed application grid and specified correlation scales for each data assimilation control variable. Therefore, they can be precomputed and stored in NetCDF files. We recommend computing these coefficients separately from the **4D-Var** application, as computational costs increase with grid size.

We evaluated and compared the **ROMS** background-error covariance matrix, both mono-scale and multi-scale operators, in the **WC13** application using four configuration cases defined by horizontal correlation length scale distributions:

* **Case 0:** Default isotropic and uniform correlation in both the **x**- and **y**-directions (parameters specified in **`s4dvar.in`**).
* **Case 1:** Isotropic correlation with a spatially varying Rossby radius, equal in both **x**- and **y**-directions (correlation file: **`wc13_Bcorr_xy.nc`**).
* **Case 2:** Anisotropic correlation with a spatially varying Rossby radius in the **x**-direction and a constant **30** km in the **y**-direction (correlation file: **`wc13_Bcorr_x.nc`**).
* **Case 3:** Anisotropic correlation with a spatially varying Rossby radius in the **y**-direction and a constant **30** km in the **x**-direction (correlation file: **`wc13_Bcorr_y.nc`**).

Below you will find maps of the **4D-Var** increments for free surface (m), surface u-momentum (m/s), surface v-momentum (m/s), surface temperature (Celsius), and surface salinity.

| Case 0               | Case 1           | Case 2           |  Case 3            |
:---------------------:|:----------------:|:----------------:|:-------------------:
|<a href="https://github.com/user-attachments/assets/aae6772b-7f9e-419b-850c-e16c3c5b8bbe"><img width="400" alt="zeta_default" src="https://github.com/user-attachments/assets/aae6772b-7f9e-419b-850c-e16c3c5b8bbe" ></a> | <a href="https://github.com/user-attachments/assets/9694d32d-6631-415e-9f8b-fca6625eb0af"><img width="400" alt="zeta_xy_multi" src="https://github.com/user-attachments/assets/9694d32d-6631-415e-9f8b-fca6625eb0af" ></a> | <a href="https://github.com/user-attachments/assets/be47c221-2f36-4cc0-b7a0-ef71ffd22917"><img width="400" alt="zeta_x_multi" src="https://github.com/user-attachments/assets/be47c221-2f36-4cc0-b7a0-ef71ffd22917" ></a> | <a href="https://github.com/user-attachments/assets/0b4b8a67-331e-415d-a45c-82fdbd169dbe"><img width="400" alt="zeta_y_multi" src="https://github.com/user-attachments/assets/0b4b8a67-331e-415d-a45c-82fdbd169dbe" ></a> |
|<a href="https://github.com/user-attachments/assets/8265af70-c8aa-47cd-928f-a45e9e1d5503"><img width="400" alt="u_default_sur" src="https://github.com/user-attachments/assets/8265af70-c8aa-47cd-928f-a45e9e1d5503" ></a> | <a href="https://github.com/user-attachments/assets/5659dd6f-ea0d-4a61-9cb7-f13a30313711"><img width="400" alt="u_xy_multi_sur" src="https://github.com/user-attachments/assets/5659dd6f-ea0d-4a61-9cb7-f13a30313711" ></a> | <a href="https://github.com/user-attachments/assets/21cb9b62-9efe-485b-97e9-6b671ed65e3c"><img width="400" alt="u_x_multi_sur" src="https://github.com/user-attachments/assets/21cb9b62-9efe-485b-97e9-6b671ed65e3c" ></a> | <a href="https://github.com/user-attachments/assets/a7d7cb08-1e60-4d0d-bcaf-d3f9a201925a"><img width="400" alt="u_y_multi_sur" src="https://github.com/user-attachments/assets/a7d7cb08-1e60-4d0d-bcaf-d3f9a201925a" ></a> |
|<a href="https://github.com/user-attachments/assets/377ce271-4037-4e53-974c-9f2cfc67d027"><img width="400" alt="v_default_sur" src="https://github.com/user-attachments/assets/377ce271-4037-4e53-974c-9f2cfc67d027" ></a> | <a href="https://github.com/user-attachments/assets/6d52a81d-cd83-408e-9b10-8e2f1750b1a9"><img width="400" alt="v_xy_multi_sur" src="https://github.com/user-attachments/assets/6d52a81d-cd83-408e-9b10-8e2f1750b1a9" ></a> | <a href="https://github.com/user-attachments/assets/f2161b6a-78af-4a7f-a9b3-5e07610c0348"><img width="400" alt="v_x_multi_sur" src="https://github.com/user-attachments/assets/f2161b6a-78af-4a7f-a9b3-5e07610c0348" ></a> | <a href="https://github.com/user-attachments/assets/a3183fc5-0fd3-4442-8119-13814344fe86"><img width="400" alt="v_y_multi_sur" src="https://github.com/user-attachments/assets/a3183fc5-0fd3-4442-8119-13814344fe86" ></a> |
|<a href="https://github.com/user-attachments/assets/780a2a09-53ec-40c6-8e64-5b8eb48c5088"><img width="400" alt="temp_default_sur" src="https://github.com/user-attachments/assets/780a2a09-53ec-40c6-8e64-5b8eb48c5088" ></a> | <a href="https://github.com/user-attachments/assets/2c3b27cc-97c9-4def-855a-56923146d3d6"><img width="400" alt="temp_xy_multi_sur" src="https://github.com/user-attachments/assets/2c3b27cc-97c9-4def-855a-56923146d3d6" ></a> | <a href="https://github.com/user-attachments/assets/f0c4da6c-4481-42dc-8853-bbe295b286aa"><img width="400"  alt="temp_x_multi_sur" src="https://github.com/user-attachments/assets/f0c4da6c-4481-42dc-8853-bbe295b286aa" ></a> | <a href="https://github.com/user-attachments/assets/fd940364-29bb-4fca-9f4c-cfdb61c25ce7"><img width="400" alt="temp_y_multi_sur" src="https://github.com/user-attachments/assets/fd940364-29bb-4fca-9f4c-cfdb61c25ce7" ></a> |
|<a href="https://github.com/user-attachments/assets/993caa7d-17db-4273-8ade-40a5f1b1e35e"><img width="400" alt="salt_default_sur" src="https://github.com/user-attachments/assets/993caa7d-17db-4273-8ade-40a5f1b1e35e" ></a> | <a href="https://github.com/user-attachments/assets/d75ac264-727d-45b4-aead-f3dfd31fca9a"><img width="400" alt="salt_xy_multi_sur" src="https://github.com/user-attachments/assets/d75ac264-727d-45b4-aead-f3dfd31fca9a" ></a> | <a href="https://github.com/user-attachments/assets/8db30dd9-63c7-44b1-9234-9392bbf76fbe"><img width="400"  alt="salt_x_multi_sur" src="https://github.com/user-attachments/assets/8db30dd9-63c7-44b1-9234-9392bbf76fbe" ></a> | <a href="https://github.com/user-attachments/assets/0692456f-a5d5-45b3-99f4-b559060eb4ac"><img width="400" alt="salt_y_multi_sur" src="https://github.com/user-attachments/assets/0692456f-a5d5-45b3-99f4-b559060eb4ac" ></a> |


The default **Case 0** cost function is compared with all three Cases run using the implicit multi-scale operators. The **4D-Var** convergence is very similar for all cases. There are differences in the final $J_{NL}$ value.

| Case 1           | Case 2           |  Case 3         | 
:-----------------:|:----------------:|:----------------:
|<a href="https://github.com/user-attachments/assets/074aabec-19a5-4877-91b8-1e1fcf5c0a7c"><img width="400" alt="CostFunction_DandXY" src="https://github.com/user-attachments/assets/074aabec-19a5-4877-91b8-1e1fcf5c0a7c" ></a> | <a href="https://github.com/user-attachments/assets/3f6702d0-2bdd-4203-be73-6bf993e24d0b"><img width="400" alt="CostFunction_DandX" src="https://github.com/user-attachments/assets/3f6702d0-2bdd-4203-be73-6bf993e24d0b" ></a> | <a href="https://github.com/user-attachments/assets/66711340-c981-460b-a7f1-22166b8802b6"><img width="400" alt="CostFunction_DandY" src="https://github.com/user-attachments/assets/66711340-c981-460b-a7f1-22166b8802b6" ></a> |


<u>**References**</u>:

- Weaver, A. and P. Courtier, 2001: Correlation modeling on the sphere using a generalized diffusion equation, _Q.J.R. Meteorol. Soc._, **127**, 1815-1846, [doi:10.1002/qj.49712757518](https://doi.org/10.1002/qj.49712757518).

- Weaver, A.T. and I. Mirouze, 2013: On the diffusion equation and its application to isotropic and anisotropic correlation modeling in variational assimilation, _Q. J. R. Meteorol. Soc._, **139,** 242-260, [doi:10.1002/qj.1955](https://doi.org/10.1002/qj.1955).

- Weaver, A.T., Tshimanga, J., and A. Piacentini, 2016: Correlation operators based on an implicitly formulated diffusion equation solved with the Chebyshev iteration, _Q. J. R. Meteorol. Soc._, **142**, 455-471, [doi: 10.1002/qj.2664](https://doi.org/10.1002/qj.2664).

- Weaver, A.T., Gürol, S., Tshimanga, J., Chrust, M., and A. Piacentini, 2018: "Time"-parallel diffusion-based correlation operators, _Q. J. R. Meteorol. Soc._, **144**, 2067-2088, [doi: 10.1002/qj.3302](https://doi.org/10.1002/qj.3302).

---

## Split Mixed-Resolution 4D-Var

The split **4D-Var** scheme allows mixed-resolution applications in which the **`background and analysis phases`** are run at a higher resolution (**outer** loops) than the **`increment phase`** doing the minimization (**inner** loops) with the tangent linear model (**TLM**) and adjoint model (**ADM**) kernels.

- The coarse grid trajectory used to linearize the **TLM** and **ADM** kernels in the **inner** loops is extracted by a factor of two **decimation** using the CPP option **`GRID_EXTRACT`** when running the higher-resolution **background** phase.
- The **mixed resolution** algorithm improves this application's computational efficiency by over **88** percent compared to the 3km non-splitted **4D-Var** in double precision. 
- In some cases, **mixed-precision** outer loops (**double**) and inner loops (**single**) are possible but **not recommended** because they affect the stability of the tangent linear and adjoint trajectories. It improves the efficiency by an additional **3** percent. However, the stability of the solution takes precedence.
- Both input and output files are processed with the **PIO-NetCDF** library, accelerating the computations.
- Grid decimation is only possible if the parent grid size satisfies **MOD(Lm+1, 2) = 0** and **MOD(Mm+1, 2) = 0**. Please check its [documentation](https://github.com/myroms/roms/wiki/ROMS-Tools#extraction-by-decimation-or-interpolation) for more information. Currently, we only support **ExtractFlag=2** for decimation in the **mixed-resolution** split **4D-Var** scheme because the land/sea masking complicates extraction at larger factors.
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

  <a href="https://github.com/user-attachments/assets/aaf2ba95-1378-4636-a135-360dc3186c71">
    <img width="940" alt="image" src="https://github.com/user-attachments/assets/aaf2ba95-1378-4636-a135-360dc3186c71" />
  </a>

- A test case is provided for a regional application of the U.S. East Coast (**USEC**), where the outer loops are run at 3km grid resolution (**561x243x50**) resolution (**CFF-USEC3**). In contrast, the inner loops (**Increment** phase) are run at a coarser 6km grid (**281x122x50**) resolution to accelerate the computations. For detailed information and Instructions about the **mixed-resolution 4D-Var test**, please check the provided test case:

  https://github.com/myroms/roms_test/blob/main/USEC/RBL4DVAR_mixres/Readme.md

  The **USEC** test case shows that 3 km and 6 km resolution increments are indistinguishable. The figures below show the increments for the **4D-Var Cycle 1**, Aug 27 - Aug 30, 2019, **ERA-5** forcing case. From top to bottom, there are 3 km and 6 km increments for free surface, potential temperature, salinity, u-velocity, and v-velocity at 20m depth.

| 3km Increments at z=20m         | 6km Increments at z=20m  |
:--------------------------------:|:-------------------------------:
|<a href="https://github.com/user-attachments/assets/2c26ba6e-7eb7-4832-97c5-c39453f18d2a"><img width="400" alt="image" src="https://github.com/user-attachments/assets/2c26ba6e-7eb7-4832-97c5-c39453f18d2a"></a> | <a href="https://github.com/user-attachments/assets/41323bdc-07c4-4b47-b519-34b2915bdb9f"><img width="400" alt="image" src="https://github.com/user-attachments/assets/41323bdc-07c4-4b47-b519-34b2915bdb9f"></a> |
|<a href="https://github.com/user-attachments/assets/438e95fc-fda0-4e62-b1a0-1ebccab4bd23"><img width="400" alt="image" src="https://github.com/user-attachments/assets/438e95fc-fda0-4e62-b1a0-1ebccab4bd23"></a> | <a href="https://github.com/user-attachments/assets/85a10cc8-7d44-478e-a9bf-5bdde1463d31"><img width="400" alt="image" src="https://github.com/user-attachments/assets/85a10cc8-7d44-478e-a9bf-5bdde1463d31"></a> |
|<a href="https://github.com/user-attachments/assets/d9e73c5c-f9e9-4be0-a9c3-19f57eeb4f30"><img width="400" alt="image" src="https://github.com/user-attachments/assets/d9e73c5c-f9e9-4be0-a9c3-19f57eeb4f30"></a> | <a href="https://github.com/user-attachments/assets/51f71eb5-efb5-4b11-a3b4-371307ae1b3b"><img width="400" alt="image" src="https://github.com/user-attachments/assets/51f71eb5-efb5-4b11-a3b4-371307ae1b3b"></a> |
|<a href="https://github.com/user-attachments/assets/5aee07da-4208-4902-8043-bd8baac52688"><img width="400" alt="image" src="https://github.com/user-attachments/assets/5aee07da-4208-4902-8043-bd8baac52688"></a> | <a href="https://github.com/user-attachments/assets/c4b536e7-82e5-4fad-bbef-b3d5b40c4c51"><img width="400" alt="image" src="https://github.com/user-attachments/assets/c4b536e7-82e5-4fad-bbef-b3d5b40c4c51"></a> |
|<a href="https://github.com/user-attachments/assets/4d060d05-04fe-4990-9cb0-7678fe795bdf"><img width="400" alt="image" src="https://github.com/user-attachments/assets/4d060d05-04fe-4990-9cb0-7678fe795bdf"></a> | <a href="https://github.com/user-attachments/assets/98eb5d34-4b6c-4f53-9b6c-f249dd1d2f1d"><img width="400" alt="image" src="https://github.com/user-attachments/assets/98eb5d34-4b6c-4f53-9b6c-f249dd1d2f1d"></a> |


Similarly, the 3 km and 6 km increments for free surface, potential temperature, salinity, u-velocity, and v-velocity at 50m depth are indistinguishable, illustrating the robustness of the **mixed-resolution 4D-Var** in the **USEC** application in a highly dynamically active region that includes the Gulf Stream.

| 3km Increments at z=50m        | 6km Increments at z=50m       |
:-------------------------------:|:-------------------------------:
|<a href="https://github.com/user-attachments/assets/2c26ba6e-7eb7-4832-97c5-c39453f18d2a"><img width="400" alt="image" src="https://github.com/user-attachments/assets/2c26ba6e-7eb7-4832-97c5-c39453f18d2a"></a> | <a href="https://github.com/user-attachments/assets/41323bdc-07c4-4b47-b519-34b2915bdb9f"><img width="400" alt="image" src="https://github.com/user-attachments/assets/41323bdc-07c4-4b47-b519-34b2915bdb9f"></a> |
|<a href="https://github.com/user-attachments/assets/6d2051e0-78ad-429f-ae31-ced2b453ab66"><img width="400" alt="image" src="https://github.com/user-attachments/assets/6d2051e0-78ad-429f-ae31-ced2b453ab66"></a> | <a href="https://github.com/user-attachments/assets/3d8e88de-a715-444d-81da-0157d3853234"><img width="400" alt="image" src="https://github.com/user-attachments/assets/3d8e88de-a715-444d-81da-0157d3853234"></a> |
|<a href="https://github.com/user-attachments/assets/46b95138-af83-43d2-a0c4-f7e36c1965b2"><img width="400" alt="image" src="https://github.com/user-attachments/assets/46b95138-af83-43d2-a0c4-f7e36c1965b2"></a> | <a href="https://github.com/user-attachments/assets/28721c28-0aed-4914-918f-3c07eb07edbb"><img width="400" alt="image" src="https://github.com/user-attachments/assets/28721c28-0aed-4914-918f-3c07eb07edbb"></a> |
|<a href="https://github.com/user-attachments/assets/7cf57d48-4cb7-4fb4-a446-16a060d772d4"><img width="400" alt="image" src="https://github.com/user-attachments/assets/7cf57d48-4cb7-4fb4-a446-16a060d772d4"></a> | <a href="https://github.com/user-attachments/assets/0cd54638-18db-40e5-8af2-29d560fd0036"><img width="400" alt="image" src="https://github.com/user-attachments/assets/0cd54638-18db-40e5-8af2-29d560fd0036"></a> |
|<a href="https://github.com/user-attachments/assets/77dbc635-f10e-4d91-8d85-b97e2d8c5fc1"><img width="400" alt="image" src="https://github.com/user-attachments/assets/77dbc635-f10e-4d91-8d85-b97e2d8c5fc1"></a> | <a href="https://github.com/user-attachments/assets/c428395c-2012-4113-a932-12f5ec698bd6"><img width="400" alt="image" src="https://github.com/user-attachments/assets/c428395c-2012-4113-a932-12f5ec698bd6"></a> |


---

## Incremental Analysis Update

Since no dynamical balance constraint is imposed on the analysis increments computed during **4D-Var**, the resulting geostrophic adjustment at the beginning of the assimilation window can generate large-amplitude inertia-gravity waves, known as **initialization shocks**. These waves typically dissipate within 12-24 hours and are not usually a concern for the physical circulations that develop at the end of the assimilation window. However, these inertia-gravity waves can be highly detrimental to coupled biogeochemical configurations in **ROMS** or those that include sediment processes. Therefore, it is desirable to suppress the generation of inertia-gravity waves during the assimilation window to the maximum extent possible. 

Initialization shock is a severe issue in numerical weather prediction (**NWP**), and mitigation attempts have a long history (_e.g._, Machenhaur, 1977). Two common approaches used to minimize the influence of initialization shock in modern **NWP** systems are the application of a digital filter (Gauthier and Thépaut, 2001) and incremental analysis updates (**IAU**; Bloom _et al._, 1996), although under certain conditions, the two approaches are equivalent (Polavarapu _et al._, 2004).

**IAU** is straightforward to implement and has been included as an option in **ROMS 4D-Var**. Following the usual convention, we will denote by $𝒙(𝑡_k)$ the ocean state vector at time $𝑡_k$. Integration of the **ROMS** nonlinear model can then be represented as $𝒙(𝑡_{k+1}) = ℳ(𝒙(𝑡_k))$ where $ℳ$ represents the nonlinear model operators. Let $[𝑡_k−\tau, 𝑡_k]$ represent the **4D-Var** data assimilation window of length $\tau$, where $𝑡_k$ is the current time. The usual practice in **4D-Var** is to compute the analysis increment $\Delta 𝒙(𝑡_k − \tau)$ at the beginning of the analysis window and then integrate $𝒙(𝑡_k − \tau) + \Delta 𝒙(𝑡_k − \tau)$ forward in time to the end of the assimilation window using the nonlinear model $ℳ$. This occurs at the end of each **4D-Var** outer loop. However, since no explicit dynamical balance constraints are imposed on $\Delta 𝒙(𝑡_k − \tau)$, the ensuing geostrophic adjustment process during the assimilation window $[𝑡_k − \tau, 𝑡_k]$ can lead to the generation of inertia-gravity waves as described above. Instead of adding the increment $\Delta 𝒙(𝑡_k − \tau)$ to the initial condition $𝒙(𝑡_k − \tau)$, the **IAU** approach imposes the increment as a forcing term in the nonlinear model so that:

$$𝒙(𝑡_{k+1}) = ℳ 𝒙(t_k)) + 𝒇(𝑡)$$

where $𝒇(𝑡) = \Delta 𝒙(𝑡_k − \tau)\Delta 𝑡/𝑇$ for $𝑡_k − \tau \leq 𝑡 \leq 𝑡_k− \tau + 𝑇$ and $𝒇(𝑡) = 0$ for $𝑡 > 𝑡_k − \tau + 𝑇$. In this way, the nonlinear model at the end of each outer loop can be gently steered toward the desired analysis increment over some time interval $[𝑡_k − \tau, 𝑡_k − \tau + 𝑇]$ during the assimilation window, with the result that the initialization shock is greatly reduced. The size of the forcing term $𝒇(𝑡)$ at each timestep $\Delta 𝑡$ depends on the choice of $𝑇$, which in turn influences the filtering properties of the **IAU** procedure. The **IAU** procedure, as implemented in **ROMS**, is illustrated in the figure below. Since the forcing amplitude is generally small, the response function resulting from **IAU** can be conveniently quantified using the tangent linear approximation described by Bloom _et al._ (1996). The connection between the **IAU** and the digital filter approach was explored by Polavarapu _et al._ (2004).

![cropped](https://github.com/user-attachments/assets/d07bc490-ecb7-4b19-b5e1-d4ec38d1ab1f)

<u>**Implementation**</u>:

In **ROMS 4D-Var**, the **IAU** is activated by the parameter **timeIAU** in **`s4dvar.in`**, where **time_IAU** represents $T$ in the equation for $𝒇(𝑡)$ introduced in above. If **timeIAU**=0, then the **IAU** is not applied, and the increment $\Delta 𝒙(𝑡_k − \tau)$ is added to the initial condition at the beginning of the analysis window as normal.

> [!NOTE]
>
> - The **IAU** is only available for dual **4D-Var** using the **`RBL4DVAR`** and **`SPLIT_RBL4DVAR`** algorithms. **IAU** is
> not currently implemented in the primal formulation of **4D-Var** (**`I4DVAR`**).
> - If **timeIAU** $\neq$ 0, the **IAU** is activated in each outer-loop. 
> - If running **`SPLIT_RBL4DVAR`**, the analysis phase can be run separately with different values of **timeIAU**
> but **only** if **timeIAU** was initially chosen as non-zero in the background and increment phases.
This allows users to explore different **timeIAU** choices without rerunning the inner loops.
> - Thanks to Andy Moore for implementing this option and writing the documentation. Notice that the PDF 
> file uses **timIAU** instead of **timeIAU** in the code.
>   [ROMS_IAU_v2.pdf](https://github.com/user-attachments/files/16570896/ROMS_IAU_v2.pdf)

<u>**References**</u>:

- Bloom, S.C., L.L. Takacs, A.M. da Silva and D. Ledvina, 1996: Data assimilation using incremental analysis updates, _Mon. Wea. Rev._, **124**, 1256-1271, [doi: 10.1175/1520-0493(1996)124<1256:DAUIAU>2.0.CO;2](https://journals.ametsoc.org/view/journals/mwre/124/6/1520-0493_1996_124_1256_dauiau_2_0_co_2.xml).
- Gauthier, P., and J.-N. Thépaut, 2001: Impact of the digital filter as a weak constraint in the preoperational 4DVAR assimilation system of Météo-France, _Mon. Wea. Rev._, **129**, 2089–2102, [doi: 10.1175/1520-0493(2001)129<2089:IOTDFA>2.0.CO;2](https://journals.ametsoc.org/view/journals/mwre/129/8/1520-0493_2001_129_2089_iotdfa_2.0.co_2.xml).
- Machenhaur, B., 1977: On the dynamics of gravity oscillations in a shallow water model with application to nonlinear initialization, _Beit. Phys. Atmos._, **50**, 253-271.
- Polavarparu, S., R. Shuzan, A.M. Clayton, D. Sankey and Y. Rochon, 2004: On the relationship between incremental analysis updating and incremental digital filtering, _Mon. Wea. Rev._, **132**, 2495-2502, [**doi**: 10.1175/1520-0493(2004)132<2495:OTRBIA>2.0.CO;2](https://journals.ametsoc.org/view/journals/mwre/132/10/1520-0493_2004_132_2495_otrbia_2.0.co_2.xml).

---

## Modeling Background Standard Deviation

In 4D-Var, the background (prior) error covariance, **B**, is a large matrix that cannot be computed or stored directly. Still, its effects can be modeled using spatial correlations **C** and spatial convolutions via diffusion operators. To convert correlations into error covariance, we multiply by a diagonal matrix of the background error standard deviations, $\bf\Sigma$. Hence,

$$ \mathbf{B = K \Sigma C \Sigma^{T} K^{T}}$$

Here, **K** is a balance operator if **`BALANCE_OPERATOR`** is activated in **ROMS**. It allows the information on unobserved state variables to be extracted from directly observed quantities by imposing linear balance relationships between temperature and other state variables using **T-S** empirical formulas, the linear equation of state, hydrostatic balance, and geostrophic balance. Please check Moore _et al._ (2011) for more information.

This update includes an approach to computing the standard deviation,  $\bf\Sigma$, directly from the background state field as an alternative to climatological values read from the input NetCDF files. It follows the work of Mogensen _et al._ (2012) by assuming the background errors are proportional to the vertical derivatives of the background field. The background field's practical standard-deviation shape has a vertical profile similar to that of its vertical derivative. For example, the difference between the background (prior) temperature and the actual temperature is due to a vertical displacement.

In the past, the standard deviation was read from input NetCDF files and computed from a long simulation of the **ROMS** application. The climatological $\bf\Sigma$ can be categorized as monthly, seasonal, or annual values.

The **`STD_MODEL`** option activates the modeling of the standard deviation from the background (prior), which is done in the new module **`background_std.F`**. If you want more information about this capability in **ROMS**, please check Moore _et al._ (2020).

New parameters are added to the 4D-Var input script **s4dvar.in** to constrain the standard deviation profile at the mixed-layer depth and deep ocean:

``` js
! Modeled standard deviation (STD) of Background Error Covariance parameters.
!
! The Mogensen et al. (2012) formulation assumes that the background errors
! are proportional to vertical derivatives of the state vector field. Its
! error has a similar field profile shape, but the difference with its
! ture error value is due to a vertical displacement.
!
! If COMPUTE_MLD is activated, the mixed-layer depth is computed using the
! criterion from Kara et al. (2000). Otherwise, it will be set to a uniform
! value provided below.

Sigma_max(isFsur) == 0.025d0           ! free surface  maximum STD value

Sigma_max(isUvel) == 0.06d0            ! U-velocity maximum STD value
 Sigma_ml(isUvel) == 0.05d0            ! U-velocity minimum STD at mixed layer
 Sigma_do(isUvel) == 0.02d0            ! U-velocity minimum STD in deep ocean
 Sigma_dz(isUvel) == 500.0d0           ! U-velocity vertical displacement

Sigma_max(isVvel) == 0.06d0            ! V-velocity maximum STD
 Sigma_ml(isVvel) == 0.05d0            ! V-velocity minimum STD at mixed layer
 Sigma_do(isVvel) == 0.02d0            ! V-velocity minimum STD in deep ocean
 Sigma_dz(isVvel) == 500.0d0           ! V-velocity vertical displacement

Sigma_max(isTvar) == 0.33d0   0.056d0  ! 1:NT tracers maximum STD
 Sigma_ml(isTvar) == 0.05d0   0.05d0   ! 1:NT tracers minimum STD at the mixed layer
 Sigma_do(isTvar) == 0.02d0   0.0028d0 ! 1:NT tracers minimum STD in the deep ocean
 Sigma_dz(isTvar) == 40.0d0   40.0d0   ! 1:NT tracer vertical displacement

      mld_uniform == -75.0d0           ! Uniform mixed layer depth value
``` 
Notice that we have the option **`COMPUTE_MLD`** to compute the mixed-layer depth using the approach of Kara _et al._ (2000), or to set a constant value with the **mld_uniform** input parameter.

Therefore, the difference between the background values of a 3D state variable $\phi_{b}$ and the true value $\phi_{t}$ is due to a vertical displacement $\delta{z}$ of the profile. Thus, to a first-order approximation
$$\phi_{t} \approx \phi_{b}(z+\delta{z}) + (\partial{\phi_{b}}/\partial{z}) $$
 
The error in $\phi_{b}$ is approximated by $(\partial{\phi_{b}}/\partial{z})\delta{z}$, and it is assumed that the **standard deviation** $\bf\Sigma$ is approximated by $\sigma_{\phi} \sim \mid(\partial{\phi_{b}}/\partial{z})\delta{z} \mid$, with the folllowing constraints:

$$ \sigma_{\phi} = \begin{cases} \hbox{\bf max}(\widehat{\sigma_{\phi}}, \enspace\sigma_{\phi}^{ml}),   &\text{if} \quad z \geq -D_{ml} \\ 
\hbox{\bf max}(\widehat{\sigma_{\phi}}, \enspace\sigma_{\phi}^{do}),  &\text{if}\quad z < -D_{ml}\end{cases} $$

where

$$ \widehat{\sigma_{\phi}} = \hbox{\bf min}(\mid(\partial{\phi_{b}}/\partial{z})\mid, \enspace\sigma_{\phi}^{max}) $$

Here, $\sigma_{\phi}^{max}$ is the maximum value of $\sigma_{\phi}$, prescribed as **`Sigma_max(:)`**, while $\sigma_{\phi}^{ml}$ and $\sigma_{\phi}^{do}$ are the minimum values in the mixed layer and deep ocean, prescribed as **`Sigma_ml(:)`** and **`Sigma_do(:)`**, respectively. The vertical displacemen $\delta{z}$ is specified in **`Sigma_dz(:)`**.

Two new routines are added, **`def_std.F`** and **`wrt_std.F`**, to write the standard deviation modeled from the background into an output NetCDF file. It will be needed in the split 4D-Var algorithms and for postprocessing. The new filename is also specified in **`s4dvar.in`**:

``` js
! If computing the standard deviation from the background (prior) state
! vector as an alternative to climatological values read from the
! input NetCDF file, enter the output standard deviation file name,
! [1:Ngrids].

       STDnameC == roms_std_c.nc
```

We plan to enhance this capability in the future. We model only the standard deviation when adjusting the initial state vector (**zeta**, **u**, **v**, **T**, and **S**). We don't have options for background error on the model (weak constraint), lateral model boundary conditions, surface tracer fluxes, and surface momentum stress. Thus, those standard deviation values are still read from input files.

Notice that the standard deviation structure for I/O management increased its inner dimension from **4** to **5** in **`mod_iounits.F`**:

``` f90
       IF (.not.allocated(STD)) THEN
         allocate ( STD(5,Ngrids) )
       END IF
````

<u>**References**</u>:

- Kara A., P. Rochford, and E. Hulburt, 2000: An optimal definition for ocean mixed layer depth, ''J. Geophys. Res.'', **105**, NoC7, pp 16, 803-16, 821, [doi: 10.1029/2000JC900072](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2000JC900072).

- Mogensen, K., M.A. Balmaseda, and A.T. Weaver, 2012: The NEMOVAR ocean data assimilation system implemented in the ECMWF ocean analysis for system 4, ''ECMWF Tech. Memorandum 668'', **59**.

- Moore, A.M., H.G. Arango, G. Broquet, B.S. Powell, A.T. Weaver, and J. Zavala-Garay, 2011: The Regional Ocean Modeling System (ROMS)  4-dimensional variational data assimilation systems, Part I - System overview and formulation, ''Prog. Oceanogr.'', **91**, 34-49, https://[doi: 10.1016/j.pocean.2011.05.004](https://www.sciencedirect.com/science/article/abs/pii/S0079661111000516).

- Moore, A., J. Zavala-Garay, H.G. Arango, C.A. Edwards, J. Anderson, and T. Hoar, 2020: Regional and basin scale applications of ensemble adjustment Kalman filter and 4D-Var ocean data assimilation systems, ''Progress in Oceanography'', **189**, 102450, [doi: 10.1016/j.pocean.2020.102450](https://www.sciencedirect.com/science/article/abs/pii/S0079661120301889?via%3Dihub).

---

