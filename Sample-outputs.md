# For setting up `dunedaq` work environment

```bash
[pplesnia@np04-srv-019 nightlyDev]$ source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
[pplesnia@np04-srv-019 nightlyDev]$ setup_dbt latest
Added /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/bin -> PATH
Added /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/scripts -> PATH
DBT setuptools loaded
[pplesnia@np04-srv-019 nightlyDev]$ dbt-create -n NFD_DEV_240808_A9 240808
Setting up the Python subsystem.

This script is calling "spack load systems@NB_DEV_240808_A9"; it will print "Finished loading"
on successful completion.

If this is the first time the "spack load ..." command has been run in
a while on this node it may take ~15 minutes; this is because cvmfs is
populating its local cache. Please be patient; subsequent runs should
take less than a minute.

Finished loading

INFO [08/09/24 10:04:19]: creating virtual_env .venv by cloning
/cvmfs/dunedaq-development.opensciencegrid.org/nightly/NFD_DEV_240808_A9/.venv.
Depending on a variety of factors this can take from several seconds to several minutes...

Total time to run /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/bin/dbt-create: 30 seconds
Start time: Fri Aug 9 10:04:11 CEST 2024
End time:   Fri Aug 9 10:04:41 CEST 2024

See https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools for build instructions

Script completed successfully
[pplesnia@np04-srv-019 sourcecode]$ cd 240808
[pplesnia@np04-srv-019 240808]$ . env.sh
Updated /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/bin -> PATH
Updated /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/scripts -> PATH
DBT setuptools loaded
Work area: '/nfs/home/pplesnia/nightlyDev/240808'

This script hasn't yet been sourced (successfully) in this shell; setting up the build environment


This script is calling "spack load fddaq@NFD_DEV_240808_A9"; it will print "Finished loading"
on successful completion.

If this is the first time the "spack load ..." command has been run in
a while on this node it may take ~15 minutes; this is because cvmfs is
populating its local cache. Please be patient; subsequent runs should
take less than a minute.

Finished loading

Now loading devtools for latest CMake, gcc, etc.

Found venv in the current workarea, activating it now...

Updating paths...
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/bin -> PATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/test/bin -> PATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python -> PYTHONPATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64 -> LD_LIBRARY_PATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/test/lib64 -> LD_LIBRARY_PATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64 -> CET_PLUGIN_PATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/test/lib64 -> CET_PLUGIN_PATH
Added /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share -> DUNEDAQ_SHARE_PATH
Added /nfs/home/pplesnia/nightlyDev/240808/sourcecode/druncschema -> DUNEDAQ_DB_PATH
...done

This script has been sourced successfully

(dbt) [pplesnia@np04-srv-019 sourcecode]$ cd sourcecode
(dbt) [pplesnia@np04-srv-019 sourcecode]$ git clone git@github.com:DUNE-DAQ/drunc.git -b develop
Cloning into 'drunc'...
remote: Enumerating objects: 5952, done.
remote: Counting objects: 100% (1535/1535), done.
remote: Compressing objects: 100% (428/428), done.
remote: Total 5952 (delta 1022), reused 1340 (delta 946), pack-reused 4417
Receiving objects: 100% (5952/5952), 1.51 MiB | 3.12 MiB/s, done.
Resolving deltas: 100% (3775/3775), done.
(dbt) [pplesnia@np04-srv-019 sourcecode]$ git clone git@github.com:DUNE-DAQ/druncschema.git -b develop
Cloning into 'druncschema'...
remote: Enumerating objects: 454, done.
remote: Counting objects: 100% (168/168), done.
remote: Compressing objects: 100% (80/80), done.
remote: Total 454 (delta 85), reused 123 (delta 62), pack-reused 286
Receiving objects: 100% (454/454), 102.41 KiB | 576.00 KiB/s, done.
Resolving deltas: 100% (254/254), done.

(dbt) [pplesnia@np04-srv-019 sourcecode]$ cd ..
(dbt) [pplesnia@np04-srv-019 240808]$ dbt-build
Executing 'cmake -DCMAKE_POLICY_DEFAULT_CMP0116=OLD -DCMAKE_MESSAGE_LOG_LEVEL=NOTICE
-DMOO_CMD=/cvmfs/dunedaq.opensciencegrid.org/spack/externals/ext-v2.1/spack-0.22.0/opt/spack/linux-almalinux9-x86_64/gcc-12.1.0/py-moo-0.6.7-ha3pgmoabupgp3ztoxjfpvr6ces7qgb7/bin/moo
-DDBT_ROOT=/cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0 -DDBT_DEBUG=false -DDBT_OPTIMIZE_FLAG=None -DCMAKE_INSTALL_PREFIX=/nfs/home/pplesnia/nightlyDev/240808/install -G Ninja
/nfs/home/pplesnia/nightlyDev/240808/sourcecode'
CMake Warning at /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/cmake/DAQTopprojHelpers.cmake:30 (_message):
  Skipping directory drunc: No CMakeLists.txt found.
Call Stack (most recent call first):
  /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/cmake/DAQTopprojHelpers.cmake:58 (message)
  /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/cmake/DAQTopprojHelpers.cmake:112 (daq_list_proj_subdirs)
  CMakeLists.txt:18 (daq_add_subpackages)


CMake Warning at /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/cmake/DAQTopprojHelpers.cmake:30 (_message):
  Package "druncschema" not provided to the daq_add_subpackages
  function in /nfs/home/pplesnia/nightlyDev/240808/sourcecode/CMakeLists.txt.
  druncschema will only be built after the provided packages are built.
  There's no guarantee this is the correct order; if you know where
  druncschema should be in the dependency hierarchy add it to its appropriate
  place in
  /nfs/home/pplesnia/nightlyDev/240808/sourcecode/dbt-build-order.cmake
Call Stack (most recent call first):
  /cvmfs/dunedaq.opensciencegrid.org/tools/dbt/v8.3.0/cmake/DAQTopprojHelpers.cmake:127 (message)
  CMakeLists.txt:18 (daq_add_subpackages)


CHECK_START;Performing Test HAS_FLTO
CHECK_PASS;Success
-- Configuring done (4.5s)
-- Generating done (0.0s)
-- Build files have been written to: /nfs/home/pplesnia/nightlyDev/240808/build
This script believes you have 32 processors available on this system, and will use as many of them as it can
Executing 'cmake --build .  --target install -j 32'
[0/2] Re-checking globbed directories...
[0/21] Generating phony_druncschema_build_info.json
[0/21] Generating codegen/include/druncschema/authoriser.pb.cc, codegen/include/druncschema/authoriser....a/token.pb.h, codegen/include/druncschema/token.grpc.pb.cc, codegen/include/druncschema/token.grpc.pb.
[1/21] Generating phony_druncschema_build_info.json
[2/21] Generating codegen/include/druncschema/authoriser.pb.cc, codegen/include/druncschema/authoriser....a/token.pb.h, codegen/include/druncschema/token.grpc.pb.cc, codegen/include/druncschema/token.grpc.pb.
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/src/dummy.cpp.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/controller.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/authoriser.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/authoriser.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/broadcast.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/broadcast.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/controller.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/session_manager.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/generic.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/generic.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/process_manager.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/process_manager.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/request_response.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/request_response.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/session_manager.grpc.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/token.pb.cc.o
[2/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/token.grpc.pb.cc.o
[3/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/src/dummy.cpp.o
[4/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/authoriser.pb.cc.o
[5/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/token.pb.cc.o
[6/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/request_response.pb.cc.o
[7/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/broadcast.pb.cc.o
[8/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/token.grpc.pb.cc.o
[9/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/generic.grpc.pb.cc.o
[10/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/request_response.grpc.pb.cc.o
[11/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/authoriser.grpc.pb.cc.o
[12/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/session_manager.pb.cc.o
[13/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/generic.pb.cc.o
[14/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/controller.pb.cc.o
[15/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/process_manager.pb.cc.o
[16/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/broadcast.grpc.pb.cc.o
[17/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/session_manager.grpc.pb.cc.o
[18/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/controller.grpc.pb.cc.o
[19/21] Building CXX object druncschema/CMakeFiles/druncschema.dir/codegen/include/druncschema/process_manager.grpc.pb.cc.o
[19/21] Linking CXX shared library druncschema/src/libdruncschema.so
[20/21] Linking CXX shared library druncschema/src/libdruncschema.so
[20/21] Install the project...
-- Install configuration: ""
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/libdruncschema.so
-- Set runtime path of "/nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/libdruncschema.so" to ""
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/druncschema_build_info.json
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/druncschema/cmake/druncschemaTargets.cmake
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/druncschema/cmake/druncschemaTargets-noconfig.cmake
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema
-- Up-to-date: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/broadcast.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/session_manager.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/controller.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/controller.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/request_response.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/authoriser.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/token.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/generic.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/generic.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/process_manager.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/authoriser.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/process_manager.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/request_response.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/broadcast.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/token.grpc.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/include/druncschema/session_manager.pb.h
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/token_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/generic_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/request_response_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/authoriser_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/controller_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/process_manager_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/token_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/authoriser_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/controller_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/session_manager_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/broadcast_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/session_manager_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/generic_pb2_grpc.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/broadcast_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/process_manager_pb2.py
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python/druncschema/request_response_pb2_grpc.py
-- Up-to-date: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/druncschema/cmake
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/request_response.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/session_manager.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/controller.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/broadcast.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/token.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/generic.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/process_manager.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share/schema/druncschema/authoriser.proto
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/druncschema/cmake/druncschemaConfigVersion.cmake
-- Installing: /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/druncschema/cmake/druncschemaConfig.cmake


CMake's build file config+generate stages took 5 seconds
Start time: Fri Aug 9 10:09:36 CEST 2024
End time:   Fri Aug 9 10:09:41 CEST 2024

CMake's build+install stages took 16 seconds
Start time: Fri Aug 9 10:09:41 CEST 2024
End time:   Fri Aug 9 10:09:57 CEST 2024

This script is ending normally. This implies your code successfully compiled; to see
build details you can either scroll up or run the following:

less -R /nfs/home/pplesnia/nightlyDev/240808/log/build_attempt_Fri_Aug_9_10_09_36_AM_CEST_2024.log

(dbt) [pplesnia@np04-srv-019 240808]$ dbt-workarea-env
Work area: '/nfs/home/pplesnia/nightlyDev/240808'

The build environment has already been setup. Skipping package load/Python environment activation.

Updating paths...
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/bin -> PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/test/bin -> PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64/python -> PYTHONPATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64 -> LD_LIBRARY_PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/test/lib64 -> LD_LIBRARY_PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/lib64 -> CET_PLUGIN_PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/test/lib64 -> CET_PLUGIN_PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/install/druncschema/share -> DUNEDAQ_SHARE_PATH
Updated /nfs/home/pplesnia/nightlyDev/240808/sourcecode/druncschema -> DUNEDAQ_DB_PATH
...done

This script has been sourced successfully
```