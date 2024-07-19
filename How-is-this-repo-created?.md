To begin with, run
```
yumdownloader --source gcc-toolset-12
```
to download the source code for the meta package.

Extract it using:
```
rpm -ivh gcc-toolset-12-12.0-6.el8.src.rpm
```

and in `rpmbuild/SPECS/gcc-toolset-12.spec`, we see the following dependencies:
```
Requires: %{scl_prefix}runtime
Requires: %{scl_prefix}gcc %{scl_prefix}gcc-c++ %{scl_prefix}gcc-gfortran
Requires: %{scl_prefix}binutils
Requires: %{scl_prefix}gdb
Requires: %{scl_prefix}dwz
Requires: %{scl_prefix}annobin-plugin-gcc
```

Now, use the following commands to download all of them:
```
yumdownloader --source gcc-toolset-12-runtime
yumdownloader --source gcc-toolset-12-gcc
yumdownloader --source gcc-toolset-12-gcc-c++
yumdownloader --source gcc-toolset-12-gcc-gfortran
yumdownloader --source gcc-toolset-12-binutils
yumdownloader --source gcc-toolset-12-gdb
yumdownloader --source gcc-toolset-12-dwz
yumdownloader --source gcc-toolset-12-annobin-plugin-gcc
```