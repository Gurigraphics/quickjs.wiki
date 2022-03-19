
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

### How Run a Module File

Create file: **data.js**  
```js
export const hello = "Hello World";
```

Create file: **example.js**  
```js
import { hello } from "data.js"
console.log( hello )
```

Execute 
```sh
qjs -m example.js
```

 -----------
