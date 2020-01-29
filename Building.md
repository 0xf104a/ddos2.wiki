# Building
Currently debug builds are supported only on the systems with `gcc-9` present.<br>
To build program in release mode:<br>

`./build.sh all`
Note that for this build command `gcc` is required.  

To build program in debug mode:<br>
`./build.sh all-debug`

Note that for this build command `gcc-9` and libraries `libasan`, `libubsan` are required.  
