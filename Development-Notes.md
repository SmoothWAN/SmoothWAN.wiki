* `glibc` is included from Debian Buster since Speedify does not provide `musl` builds. Lib included: `libc6_2.31-13+deb11u2`
* Model-View Lua based LuCI apps are bugged with newer OpenWRT versions, the following apps are included and not packaged for compatibility:
> luci-app-wifibasic  
> luci-app-swanportfw  
> luci-app-swaninterfaces  
