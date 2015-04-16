It took me a while to figure out how to configure these two things and use them both in a MS VS project. All you need to do is the following.

## Download

## Project Configuration

* Make sure that your project is targeting x86 (Win32) platform instead of x64 platform.
  * Go to `BUILD` > `Configuration Manager`:
      * Select Win32 under the drop down menu in the Platform column

* Make sure that you are using the myo32.lib instead of myo64.lib
   * Assuming that you have correctly configured the path to the lib files (Which should be done by setting Additional Library Directories in Linker > General
        * **Note** : You can use **$(SolutionDir)** to make relative path!
   * Go to Linker > Input, and in `Additional Dependencies`, put myo32.lib

* Make sure that you have included the path to `matplotpp` libraries. There are two static lib files: `MatPlot_static.lib` and `freeglut_static.lib`. Make sure you have those added to you `Additional Dependencies`, through the same steps as above.

## Initial Code:

* You will need both a main.cpp and Graphics.cpp to run the matplotpp library functionalities.

Here is a pretty enough template:

    #include "matplotpp.h"
    #include <conio.h>
    #include <windows.h>

    #define _USEGRAPHICS true

    const int n = 100;
    double y[n];


    int main(int argc,char* argv[])
    {
	    bool graphics_exit = FALSE;
	    int i;
	    double t=0;
	
	    printf("\nMain:>\t Starting graphics");
	    if(_USEGRAPHICS) 
		    Graphics_init(argc, argv, 20, 10, 1200, 800, &graphics_exit, "MatPlotPP Examples"); //Set up graphics
	
	    t=0;
	    printf("\nMain:>\t Enterning user functions");
	    while(!graphics_exit && !_kbhit() ) // you are not using graphics
	    { 
		    // Do something
		    for(i=0;i<n;++i)
		    	    y[i]=sin((double)i/5 + t);
		
		    t = (t==10)? 0 : t+.005;
		    Sleep(1);
	    }
	    printf("\nMain:>\t User functions exited");
	
	    if(_USEGRAPHICS) 
		    Graphics_Close();

	    //Sleep(5000);

	    printf("\nMain:>\t Press enter to exit");
	    //getchar();
	    return 0;
    }