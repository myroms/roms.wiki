# Regional Ocean Modeling System (ROMS)

![roms_fill4_github](https://github.com/myroms/roms/assets/23062912/79d27c4e-4761-4eb9-8f36-a3900009df04)
![roms_src_600px](https://github.com/myroms/roms/assets/23062912/9614032b-055c-4faa-a453-99ca21eff11e)

## Instructions

Use the following command to download the **ROMS** source code:
```
git clone https://github.com/myroms/roms.git                 (default)
git clone https://github.com/myroms/roms.git <source_dir>
```
The idealized and realistic **ROMS** Test Cases and the Matlab processing software can be downloaded from:
```
git clone https://github.com/myroms/roms_test.git
git clone https://github.com/myroms/roms_matlab.git
```
We highly recommend that Users clone all the **ROMS** repositories from the same root directory in your computer, and define the **`ROMS_ROOT_DIR`** variable in their computer shell logging environment, specifying where the User cloned/downloaded the **ROMS** source code, Test Cases, and Matlab processing software:
```
setenv ROMS_ROOT_DIR  MyDownlodLocationDirectory
```
The **build** scripts will use this environmental variable when compiling any of
the **ROMS Test Cases** without the need to customize the location of the
**ROMS** source code. Also, it is used for loading the path of Matlab scripts in
the **startup.m** configuration file.