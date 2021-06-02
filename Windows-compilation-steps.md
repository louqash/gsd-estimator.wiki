## Requiremets
1. Visual Studio Build tools
Download [Visual Studio build tools](https://visualstudio.microsoft.com/pl/downloads/#build-tools-for-visual-studio-2019).\
During installation check at least `Desktop development with C++`

2. Git
You can download git for windows from [here](https://git-scm.com/).

## Build steps
In case you don't have visual studio's tools in `%PATH%` run `Developer Command Prompt for VS` instead of powershell or default command prompt.

First you need to clone the repo recursively (with submodules)
```bash
git clone --recursive https://github.com/srokadev/GSDEstimator.git
cd GSDEstimator
```

Then create build directory and run cmake. This will generate appropriate scripts in build directory.
```bash
mkdir build
cmake -B build
```

Now you can compile it. This should start MSBuild and save executable in `build/Release` directory.
```bash
cmake --build build --config Release
```
