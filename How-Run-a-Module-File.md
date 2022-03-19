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