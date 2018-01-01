# ** How to use this library to compile a complete android system?**

### you need to synchronize an android source code first，then use the git clone this library to the path：$(TOP)/device/
### Using commands at the terminal: 
  source. /build/envsetup.sh
  lunch sm_nx569j-userdebug || lunch sm_nx569j-user || lunch sm_nx569j-eng
  brunch sm_nx569j-userdebug || lunch sm_nx569j-user || lunch sm_nx569j-eng