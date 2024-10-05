This section deals with creating your first window with WinGui2.
The Full Code Sample is Shown below:

```#include<WinGuiLib.h>
 int WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow)
 {
     STYLE style = { {100,100,100},0,WS_OVERLAPPEDWINDOW,L"win1",1};
     
     Window* Window1= createWindow(600, 800, 100, 100, L"dd", style, DefHandler, NULL);
     StartLoop();
     
     free(myWindow);


 }           
```
The first two lines are nothing but, including the library and the WinMain function. 
### STYLE:
 
a STYLE structure contains information about the color, extended and normal styles, the category of window and wether the window should be painted     by default. 
this structure can be used across multiple windows with the same type,color and style.

### Window:

this line shows a window pointer which is filled using a createWindow function. this function takes a size,position,title,STYLE structure,Handler Function,handle to parent window.

## Remarks:

### Handler Function

The Handler Function is the function that recieves all messages from the system along with a pointer to the window for whom the message was sent.in our example the handler of Window1 is set to DefHandler which is defined in the library.DefHandler is empty if you peek at its definition this is because painting and destruction of the window is handled by the library and the handler is only responsible for other messages. You can define your own Handler if you want which is shown in the next section.

### Freeing the Window

free() is called at the end of execution so that a memory leak does not happen

### STYLE defintion

the last parameter of a STYLE struct is whether the window should be painted by default or not as said above.this feature is present so that things like graphics libraries or complex painting routines can be implemented without causing artifacts and glitching due to two paint cycles occurring.