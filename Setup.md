# Prerequisites
* Visual Studio 2015 or 2017
* Physics Engine (Currently support PhysX)

# PhysX Setup
* Download and build [[PhysX SDK|https://developer.nvidia.com/physx-sdk]]. 
* Add your PhysX installation path to your system environment variable as **Physx**

# Generating Visual Studio Project
* Run from your command line in the project path:
   **Binaries\premake5.exe vs2017 --with-opengl --with-physX**
* OR simply run GenerateVS2017.bat provided in the repo

# Build and Run Demo Project
* Open generated visual studio project from the previous step using your Visual Studio.
* Select one of the demo projects under "Demo" folder in Solution Explorer in Visual Studio.