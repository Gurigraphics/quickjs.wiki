
Initialize and get args
```c
#include <stdio.h>
#include <string.h>
#include <quickjs.h>

int main(int argc, char const *argv[]) {
 
  int exitCode = 0;

  // Create Runtime and Context 
  JSRuntime *rt = JS_NewRuntime();
  JSContext *ctx = JS_NewContext(rt);
 
  // Get args 
  for (int i = 1; i < argc; ++i) { 
      printf("arg%d is: %s\n", i, argv[i]); 
  }  
 
  // Destroy Context and Runtime 
  JS_FreeContext(ctx);
  JS_FreeRuntime(rt);
  return exitCode;
}
```

Compile
```sh
gcc -c -Os -Wall -I./quickjs/include test1.c
gcc -Wl,-s -L./quickjs/lib test1.o -l quickjs -l m -o test1 
test1 2 3 test

#arg1 is: 2
#arg2 is: 3
#arg3 is: test
```
