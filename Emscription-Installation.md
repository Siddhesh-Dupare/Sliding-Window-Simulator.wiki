# Emscription Installation on Windows

**Get the emsdk repo in your local machine** <br/>
git clone https://github.com/emscripten-core/emsdk.git

**Enter that directory** <br/>
cd emsdk

**Fetch the latest verison of the emsdk (not needed the first time you clone)** <br/>
git pull

**Download and insall the latest SDK tools.** <br/>
emsdk install latest

**Make the 'latest' SDK 'active' for the current user. (writes .emscription file)** <br/>
emsdk activate latest --permanent

**Activate PATH and other environment variables in the current terminal** <br/>
source emsdk_env.bat

