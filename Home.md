
 -----------

### Hello World Binary File

Create file: **hello.js**  
```js
console.log( "Hello world" )
```

Compile file: **hello.js** to: **hello.c**
```sh
qjsc -e -o hello.c hello.js
```

Compile file: **hello.c** to **hello.exe**
```sh
gcc -D_GNU_SOURCE -I./ -o hello hello.c -static -s -L./ -lquickjs -lm -ldl -lpthread 
```
