When viewing production logfiles outside of the Run Control tools, these typically contain ASCII formatting characters, which may make reading the logfiles unclear (e.g. if read using a text-based CLI tool like `emacs` or `vim`). An example of thwat these look like is this
```
### Attempt to find and apply cpu mask for the following processes: ^[[1;35mdict_keys^[[0m^[[1m(^[[0m^[[1m[^[[0m^[[32m'daq_application'^[[0m^[[1m]^[[0m^[[1m)^\
[[0m
   -> Found process to mask!
      + Command line: daq_application -s main-np02-crt -k np02-session -n runp04srv031tde -c rest:^[[35m/^[[0m^[[35m/^[[0m^[[95mnp04-srv-031^[[0m:^[[1;36m0^[[\
0m -d oksconflibs:^[[35m/nfs/sw/dunedaq/dunedaq-fddaq-v5.7.2-dev-crt/shifter-configs/current_config/^[[0m^[[95mnp02_2026-11-17_11-37-33.data.xml^[[0m
      + Process ID ^[[1m(^[[0mPID^[[1m)^[[0m: ^[[1;36m782312^[[0m
      + Detailed memory info: ^[[1;35mpmem^[[0m^[[1m(^[[0m^[[33mrss^[[0m=^[[1;36m153370308608^[[0m, ^[[33mvms^[[0m=^[[1;36m156536139776^[[0m, ^[[33mshared^[[0\
m=^[[1;36m58720256^[[0m, ^[[33mtext^[[0m=^[[1;36m176128^[[0m, ^[[33mlib^[[0m=^[[1;36m0^[[0m, ^[[33mdata^[[0m=^[[1;36m155701063680^[[0m, ^[[33mdirty^[[0m=^[[1;\
36m0^[[0m^[[1m)^[[0m
      + Memory info: Resident Set Size ^[[1m(^[[0mRSS^[[1m)^[[0m: ^[[1;36m146265.32^[[0m ^[[1m[^[[0mMB^[[1m]^[[0m | Virtual Memory Size ^[[1m(^[[0mVMS^[[1m)^[\
[0m: ^[[1;36m149284.50^[[0m ^[[1m[^[[0mMB^[[1m]^[[0m
^[[35m/cvmfs/dunedaq.opensciencegrid.org/spack/releases/coredaq-v5.7.2-a9-1/spack-0.22.0/opt/spack/linux-almalinux9-x86_64/gcc-14.3.0/datahandlinglibs-v3.2.7-\
3ej7w5lepvarbdpwib5tznzncvar5f5v/bin/^[[0m^[[95mreadout-affinity.py^[[0m:^[[1;36m117^[[0m: DeprecationWarning: ^[[1;35mconnections^[[0m^[[1m(^[[0m^[[1m)^[[0m \
is deprecated and will be removed; use
^[[1;35mnet_connections^[[0m^[[1m(^[[0m^[[1m)^[[0m instead
  connections = ^[[1;35mproc.connections^[[0m^[[1m(^[[0m^[[1m)^[[0m
      + Network connection count: ^[[1;36m90^[[0m
      + Children count: ^[[1;36m0^[[0m
      + Thread count: ^[[1;36m531^[[0m
      + Parent mask specified! Applying mask for every children and thread!
        - mask: ^[[1m[^[[0m^[[1;36m0^[[0m, ^[[1;36m1^[[0m, ^[[1;36m2^[[0m, ^[[1;36m3^[[0m, ^[[1;36m4^[[0m, ^[[1;36m5^[[0m, ^[[1;36m6^[[0m, ^[[1;36m7^[[0m, ^[[\
1;36m8^[[0m, ^[[1;36m9^[[0m, ^[[1;36m10^[[0m, ^[[1;36m11^[[0m, ^[[1;36m12^[[0m, ^[[1;36m13^[[0m, ^[[1;36m14^[[0m, ^[[1;36m15^[[0m, ^[[1;36m16^[[0m, ^[[1;36m17\
^[[0m, ^[[1;36m18^[[0m, ^[[1;36m19^[[0m, ^[[1;36m20^[[0m, ^[[1;36m21^[[0m, ^[[1;36m22^[[0m, ^[[1;36m23^[[0m, ^[[1;36m24^[[0m, ^[[1;36m25^[[0m, ^[[1;36m26^[[0m\
, ^[[1;36m27^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m, ^[[1;36m30^[[0m, ^[[1;36m31^[[0m, ^[[1;36m64^[[0m, ^[[1;36m65^[[0m, ^[[1;36m66^[[0m, ^[[1;36m67^[[0m, ^[[\
1;36m68^[[0m, ^[[1;36m69^[[0m, ^[[1;36m70^[[0m, ^[[1;36m71^[[0m, ^[[1;36m72^[[0m, ^[[1;36m73^[[0m, ^[[1;36m74^[[0m, ^[[1;36m75^[[0m, ^[[1;36m76^[[0m, ^[[1;36m\
77^[[0m, ^[[1;36m78^[[0m, ^[[1;36m79^[[0m, ^[[1;36m80^[[0m, ^[[1;36m81^[[0m, ^[[1;36m82^[[0m, ^[[1;36m83^[[0m, ^[[1;36m84^[[0m, ^[[1;36m85^[[0m, ^[[1;36m86^[[\
0m, ^[[1;36m87^[[0m, ^[[1;36m88^[[0m, ^[[1;36m89^[[0m, ^[[1;36m90^[[0m, ^[[1;36m91^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m94^[[0m, ^[[1;36m95^[[0m^[[\
1m]^[[0m
      + Thread masks specified! Applying thread specific masks!
        - For thread cleanup-^[[1;36m301^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m301^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m302^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m302^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m303^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m303^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m308^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m308^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m304^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m304^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m309^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m309^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m307^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m307^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m310^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m310^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m306^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread periodic-^[[1;36m306^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^\
[[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
        - For thread cleanup-^[[1;36m305^[[0m applying mask ^[[1m[^[[0m^[[1;36m90^[[0m, ^[[1;36m27^[[0m, ^[[1;36m92^[[0m, ^[[1;36m93^[[0m, ^[[1;36m26^[[0m, ^[\
[1;36m91^[[0m, ^[[1;36m28^[[0m, ^[[1;36m29^[[0m^[[1m]^[[0m
```

In order to make these easier to read, these are the recommended tools to make this easier to read:
 - `less -R <file_path>` - the `-R` option tells `less` to render the ASCII characters correctly. The following screenshot shows the rendering with this tool.
<img width="999" height="861" alt="image" src="https://github.com/user-attachments/assets/4539adb2-41a0-4e8c-a395-2b333481b642" />


 - `sed -u 's/\x1b\[[0-9;]*m//g' logfile.log | vim -R -` - this strips out the ASCII characters and allows the user to use `vim` as normal. The following screenshot shows the rendering with this tool.
<img width="1005" height="819" alt="image" src="https://github.com/user-attachments/assets/52d1fc75-221f-4b2a-abcd-64400e042488" />
