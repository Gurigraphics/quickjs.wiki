
Create file: raylibJS.c

```c
#include <quickjs.h>
#include <errno.h> 
#include <string.h>   
#include "cutils.h"
#include "stdio.h"    
#include "raylib.h"      

/*Setup init configuration flags (view FLAGS) 
  NOTE: If you want to use the default values, just call raylib_js_init()
*/ 
/*void SetConfigFlags(unsigned int flags); */                           
static JSValue rl_set_config_flags(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	int flags;

	if (JS_ToInt32(ctx, &flags, argv[0]))
		return JS_EXCEPTION;

	SetConfigFlags((unsigned char)flags);

	return JS_UNDEFINED;
}

/* void SetTargetFPS(int fps);  
 * This function selects maximum number of FPS (maximum number of frames)
 * that will be guaranteed in both WaitForEndOfFrame() and EndFrame().
 *
 * NOTE: If the application doesn't call both, neither EndFrame() nor
 * WaitForEndOfFrame(), the FPS in the title bar will not be updated.
 */
static JSValue rl_set_target_fps(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	int fps;

	if (JS_ToInt32(ctx, &fps, argv[0]))
		return JS_EXCEPTION;

	SetTargetFPS(fps);

	return JS_UNDEFINED;
}

 
/* Initialize window and OpenGL context 
 * NOTE: InitWindow() is called only once (the first time a window is created).
 * InitWindow() has to be called again everytime the window is re-created (re-init).
 */
/* void InitWindow(int width, int height, const char *title); */
static JSValue rl_init_window(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	//verify args total
	if (argc != 3) {
		JS_ThrowInternalError(ctx, "initWindow: wrong number of arguments, expected 3");
		return JS_EXCEPTION;
	} 
 
	int w, h; 
	const char* title = NULL; 

	if (JS_ToInt32(ctx, &w, argv[0]))
		return JS_EXCEPTION;
	
	if (JS_ToInt32(ctx, &h, argv[1]))
		return JS_EXCEPTION;

	title = JS_ToCString(ctx, argv[2]);
	if (title == NULL)
		return JS_EXCEPTION;

	InitWindow(w, h, title);

	return JS_UNDEFINED;
} 

/* Check if KEY_ESCAPE pressed or Close icon pressed 
 * NOTE: This function is not updated when window is in fullscreen mode
 * Returns true if QUIT event happened
 */
/* bool WindowShouldClose(void); */
static JSValue rl_window_should_close(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	return JS_NewBool(ctx, WindowShouldClose());
}

/* Close window and unload OpenGL context 
 * NOTE: This function doesn't return until the user closes the window
 */
/* void CloseWindow(void); */
static JSValue rl_close_window(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	CloseWindow();
	return JS_UNDEFINED;
} 

/*Setup canvas (framebuffer) to start drawing 
  NOTE: This function must be called before any drawing command
*/
/*void BeginDrawing(void); */
static JSValue rl_begin_drawing(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	BeginDrawing();
	return JS_UNDEFINED;
}

/*End canvas drawing and swap buffers (double buffering)
  NOTE: EndDrawing() must be called at the end of the rendering.
  This will perform a buffer swap on the GPU and make the rendered 
  image visible.
*/
/* void EndDrawing(void); */
static JSValue rl_end_drawing(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	EndDrawing();
	return JS_UNDEFINED;
}

/* Set background color (framebuffer clear color)
 * NOTE: This function can change the background color of the
 *       current drawing target (framebuffer)
 * NOTE: This function has no effect on the current texture bound to the GPU.
 */
/*void ClearBackground(int r, int g, int b, int a); */
static JSValue rl_clear_background_rgba(JSContext* ctx, JSValueConst this_val, int argc, JSValueConst* argv)
{
	//verify args total
	if (argc != 4) {
		JS_ThrowInternalError(ctx, "clearBackgroundRGBA: wrong number of arguments, expected 4");
		return JS_EXCEPTION;
	}
	
	Color color = BLACK;  
	int r, g, b, a;

	if (JS_ToInt32(ctx, &r, argv[0]))
		return JS_EXCEPTION;
	if (JS_ToInt32(ctx, &g, argv[1]))
		return JS_EXCEPTION;
	if (JS_ToInt32(ctx, &b, argv[2]))
		return JS_EXCEPTION;
	if (JS_ToInt32(ctx, &a, argv[3]))
		return JS_EXCEPTION;

	color.r = (unsigned char)r;
	color.g = (unsigned char)g;
	color.b = (unsigned char)b;
	color.a = (unsigned char)a;

	ClearBackground(color);

	return JS_UNDEFINED;	 
} 

const JSCFunctionListEntry js_raylibJS_funcs[] = {
 /* MODULE CORE | Window-related functions -------------------------------------------*/
	/* void InitWindow(int width, int height, const char *title); */
	JS_CFUNC_DEF("initWindow", 3, rl_init_window),
	/* bool WindowShouldClose(void);      */
 	JS_CFUNC_DEF("windowShouldClose", 1, rl_window_should_close),
	 /* void CloseWindow(void); */
	JS_CFUNC_DEF("closeWindow", 0, rl_close_window),
/* MODULE CORE | Misc. functions ----------------------------------------------------*/
	/*void SetConfigFlags(unsigned int flags); */
	JS_CFUNC_DEF("setConfigFlags", 1, rl_set_config_flags),
/* MODULE CORE | Timing-related functions -------------------------------------------*/
	/* void SetTargetFPS(int fps);*/
	JS_CFUNC_DEF("setTargetFps", 1, rl_set_target_fps),	

/* MODULE CORE | Drawing-related functions -------------------------------------------*/
	/*void BeginDrawing(void); */ 
	JS_CFUNC_DEF("beginDrawing", 0, rl_begin_drawing),
	/*void EndDrawing(void); */
	JS_CFUNC_DEF("endDrawing", 0, rl_end_drawing), 
	/* void ClearBackground(int r, int g, int b, int a); */
	JS_CFUNC_DEF("clearBackgroundRGBA", 1, rl_clear_background_rgba),
};  

int js_raylibJS_init(JSContext *ctx, JSModuleDef *m)
{
	return JS_SetModuleExportList(ctx, m, js_raylibJS_funcs, countof(js_raylibJS_funcs));
}

JSModuleDef *js_init_module_raylibJS(JSContext *ctx, const char *module_name)
{
  JSModuleDef *m;
  m = JS_NewCModule(ctx, module_name, js_raylibJS_init);
  if (!m) 
      return NULL;
  JS_AddModuleExportList(ctx, m, js_raylibJS_funcs, countof(js_raylibJS_funcs));
  return m;
}
```

Create file: game.js
```js
import * as raylibJS from 'raylibJS'

const ConfigFlag ={
	/** Set to show raylib logo at startup */
	FLAG_SHOW_LOGO          : 1,
	/** Set to run program in fullscreen */
	FLAG_FULLSCREEN_MODE    : 2,
	/** Set to allow resizable window */
	FLAG_WINDOW_RESIZABLE   : 4,
	/** Set to disable window decoration (frame and buttons) */
	FLAG_WINDOW_UNDECORATED : 8,
	/** Set to allow transparent window */
	FLAG_WINDOW_TRANSPARENT : 16,
	/** Set to create the window initially hidden */
	FLAG_WINDOW_HIDDEN      : 128,
	/** Set to try enabling MSAA 4X - Force anti-aliasing i.e. smooths the edges of images and makes them more pleasant */
	FLAG_MSAA_4X_HINT       : 32,
	/** Set to try enabling V-Sync on GPU */
	FLAG_VSYNC_HINT         : 64,
}   
  
const screenWidth = 1080; 
const screenHeight = 1920;  
const title = "Welcome to QuickJS+raylib!";

raylibJS.setConfigFlags(ConfigFlag.FLAG_WINDOW_RESIZABLE || ConfigFlag.FLAG_MSAA_4X_HINT);
 
raylibJS.initWindow(screenWidth, screenHeight, title)
raylibJS.setTargetFps(60);    
  
while (!raylibJS.windowShouldClose()) {

	raylibJS.beginDrawing(); 
	raylibJS.clearBackgroundRGBA(0, 255, 255, 255);
	raylibJS.endDrawing();
}

raylibJS.closeWindow();
  ```

create file: makefile

```
OBJDIR=.obj
CC=gcc
CFLAGS=-g -Wall -MMD -MF $(OBJDIR)/$(@F).d -Wno-array-bounds
LDFLAGS=-flto
CFLAGS_OPT=$(CFLAGS) -O2 -flto
DEFINES:=-D_GNU_SOURCE
CFLAGS+=$(DEFINES)  

LIBS=-L./quickjs/lib/ -lquickjs -lm -ldl -lpthread -L./raylib/lib -lraylib -lopengl32 -lgdi32 -lwinmm  
INCLUDES=-I./quickjs/include -I./raylib/include -I./raylibJS/include   
 
$(OBJDIR):
	mkdir -p $(OBJDIR)

game: $(OBJDIR) $(OBJDIR)/raylibJS.o $(OBJDIR)/raylibJS_main.o
	$(CC) $(LDFLAGS) $(CFLAGS_OPT) -o $@ $(OBJDIR)/raylibJS_main.o $(OBJDIR)/raylibJS.o $(LIBS)
	strip ./game.exe

$(OBJDIR)/raylibJS.o: raylibJS.c
	$(CC) $(LDFLAGS) $(CFLAGS_OPT) -c $(INCLUDES) -o $@ raylibJS.c

$(OBJDIR)/raylibJS_main.o: raylibJS_main.c
	$(CC) $(LDFLAGS) $(CFLAGS_OPT) -c $(INCLUDES) -o $@ raylibJS_main.c

raylibJS_main.c: game.js
	./quickjs/bin/qjsc -flto -e -M raylibJS,raylibJS -m -o $@ game.js
	
clean:
	rm ./raylibJS_main.c
	rm -rf $(OBJDIR)

# The option -M enables the C module to be imported from the script as following: import { open, close } from "process"
# The flag -Wl,--subsystem,windows, remove the console prompt 
```



## How create Raylib files

1-Execute in cmd
```
git clone https://github.com/raysan5/raylib
cd raylib/src
mingw32-make PLATFORM=PLATFORM_DESKTOP
```
2-Create folder "raylib"

3-Create folder "lib"

4-Insert files

- raylib.dll
- libraylibdll.a
- libraylib.a

5-Create folder "include"

6-Insert files

- raygui.h
- raylib.h
- raymath.h
- rlgl.h


## How create Quickjs files

Tutorial

https://github.com/Gurigraphics/quickjs/wiki/01.-How-Build-Windows

1-Create folder "quickjs"

2-Create folder "lib"

3-Insert file

- libquickjs.a

4-Create folder "include"

5-Insert files

- cutils.h
- quickjs-libc.h
- quickjs.h
 
6-Create folder "bin"

7-Insert files

- qjs.exe
- qjsc.exe



## How compile

Execute in cmd
```
make
```

## Project already conmpiled

https://github.com/Gurigraphics/Raylib-Quickjs---Introduction

## How add new functions

All functions list

https://www.raylib.com/cheatsheet/cheatsheet.html

Another examples in Raylib old version 2.0

https://github.com/sntg-p/QuickJS-raylib

