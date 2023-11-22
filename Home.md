Welcome to the GRBL wiki!
I don't get instal grbl in arduino IDE 2.x. 
The correct installation structure must look like this:
<Sketchbook location>/
├── libraries/
│   └── grbl/
│       ├── examples/
│       │   └── ...
│       ├── grbl.h
│       └── ...
└── ...
but I just found:
grbl
  examples
    grblupload
    grblwritew_buildinfo 
grbl does not appear