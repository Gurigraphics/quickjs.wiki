
##### 1. Download and install MSYS2 in C:\msys64
"msys2-x86_64-20220128.exe"
https://www.msys2.org/

##### 2. Run msys2.exe

##### 3. Install mingw
Execute in msys:
```sh
pacman -Syu
pacman -Su
pacman -S --needed base-devel mingw-w64-x86_64-toolchain
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-make mingw-w64-x86_64-dlfcn
echo "#! /bin/sh" > /mingw64/bin/make
echo "\"mingw32-make\" \"\$@\"" >> /mingw64/bin/make
```

##### 4. Add to variable PATH
```sh
C:\msys64\mingw64\bin
C:\msys64\usr\bin
```

##### 5. Clone this repository
```sh
git clone https://github.com/Gurigraphics/quickjs.git
```

##### 6. Build: Run in CMD
```sh
cd quickjs
make LDEXPORT="-static -s"
```
Generated files: qjs.exe | qjsc.exe | run-test262.exe
 
 
 ### To build 32 bits
  -----------
 ```sh  
pacman -S --needed base-devel mingw-w64-i686-toolchain 
pacman -S mingw-w64-i686-gcc mingw-w64-i686-make mingw-w64-i686-dlfcn
echo "#! /bin/sh" > /mingw32/bin/make
echo "\"mingw32-make\" \"\$@\"" >> /mingw32/bin/make
```