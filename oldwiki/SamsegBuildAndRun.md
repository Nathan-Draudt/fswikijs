#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup and CmetGroup.''

'''See: [[Samseg]]'''

= Building and Running Samseg =

== Samseg Build ==

=== At martinos (centos 7): ===

=== requirements ===

 * cmake 3.5.2
 * gcc 4.8.5
 * matlab 8.0
 * itk 4.9.1 (with V3)

==== compiling GEMS2 ====

 1. create an install directory for the GEMS2 compilation {{{<your GEMS install>}}} and cd into it
 2. set ITK_DIR environment variable:
 {{{
$> export ITK_DIR=/usr/pubsw/packages/itk/4.9.1/build
 }}}
 3. run ccmake 3.5:
 {{{
$> /usr/pubsw/packages/cmake/3.5.2/bin/ccmake <your repo>/GEMS2
 }}}
Hit 'c' to do the initial configuration. After each edit, hit 'c' to
update the configuration (eg, it will add Matlab_ROOT_DIR after the
BUILD_MATLAB flag is turned on). When complete, there should be a 'g'
that shows up in the options at the bottom meaning that it is
possible to save the configuration. If you hit 'g', it will generate
files and exit. Also, if you cannot find an item, try hitting 't' to
show all items. Note: -fPIC may or may not be needed.

Use the following configuration settings:
 {{{
BUILD_EXECUTABLES                OFF
BUILD_GUI                        OFF
BUILD_MATLAB                     ON
BUILD_SHARED_LIBS                ON
BUILD_TESTING                    OFF
CMAKE_BUILD_TYPE                 Release
CMAKE_CXX_FLAGS                  -fPIC
CMAKE_C_FLAGS                    -fPIC
CMAKE_INSTALL_PREFIX             <your GEMS install>
CUDA_HOST_COMPILER               /usr/bin/cc
CUDA_TOOLKIT_ROOT_DIR            /usr/local/cuda
CUDA_USE_STATIC_CUDA_RUNTIME     ON
CUDA_rt_LIBRARY                  /usr/lib64/librt.so
ITK_DIR                          /usr/pubsw/packages/itk/4.9.1/build
Matlab_ROOT_DIR                  /usr/pubsw/common/matlab/8.4
 }}}
 4. make:
 {{{
$> /usr/pubsw/packages/cmake/3.5.2/bin/cmake <your repo>/GEMS2
$> make
 }}}

==== compiling run_samseg ====

 1. you can add these dependencies to your startup.m:
 {{{
path(path,'<your GEMS install>/bin');
path(path,fsmatlab);
 }}}
 or you can modify the mcc command in {{{<your repo>/matlab/samseg/mkbin}}} to something like this (although I believe this is more bug-prone):
 {{{
mcc  -m -v -R -singleCompThread -I '<your GEMS install>/bin' -I '<your_freesurfer_repo>/matlab' -I '<your_freesurfer_repo>/matlab/samseg' run_samseg
 }}}
 2. compile:
 {{{
$> cd <your repo>/matlab/samseg
$> ./mkbin
 }}}

== Samseg Run ==

To execute samseg, make sure the run_samseg binary is available to you:
{{{
$> export PATH=$PATH:<your repo>/matlab/samseg
$> samseg --bin --i <input volume> --o <output dir>
}}}
