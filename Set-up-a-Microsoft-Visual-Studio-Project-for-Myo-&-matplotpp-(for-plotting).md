It took me a while to figure out how to configure these two things and use them both in a MS VS project. All you need to do is the following.

### Download

### Project Configuration

1. Make sure that your project is targeting x86 (Win32) platform instead of x64 platform.
  * Go to `BUILD` > `Configuration Manager`:
      * Select Win32 under the drop down menu in the Platform column

2. Make sure that you are using the myo32.lib instead of myo64.lib
   * Assuming that you have correctly configured the path to the lib files (Which should be done by setting Additional Library Directories in Linker > General
        * **Note** : You can use **$(SolutionDir)** to make relative path!
   * Go to Linker > Input, and in `Additional Dependencies`, put myo32.lib
   * This is because, `matplotpp` requires x86 platform. If you don't use myo32 and stay with x64, you will probably get an error `C1905 front end and back end not compatible (must target same processor)`


3. Make sure that you have included the path to `matplotpp` libraries. There are two static lib files: `MatPlot_static.lib` and `freeglut_static.lib`. Make sure you have those added to you `Additional Dependencies`, through the same steps as above.

4. Make sure that you have the correct `Runtime Library`. Or you will probably get an error like this:

* `LNK2038 mismatch detected for 'RuntimeLibrary': value 'MTd_StaticDebug' doesn't match value 'MDd_DynamicDebug' in main.obj`

    * Typically, to fix this in this situation, go to `Project Properties` > `C/C++` > `Code Generation`, and change `Runtime Library` to make it **exactly the same for all files**. In the favor of `matplotpp`, you need to change it to the one ending with `MTd`. (I will edit this once I make sure exactly what it is)

    * Here is a very very useful question on StackOverflow. http://stackoverflow.com/questions/14714877/crypto-mismatch-detected-for-runtimelibrary

### Initial Code (If you don't want to be flexible and don't want to worry about OpenGL stuff):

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
		    Graphics_init(argc, argv, 20, 10, 1200, 800, 
                         &graphics_exit, "MatPlotPP Examples"); //Set up graphics
	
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

For Graphics.cpp, here is a very rough example that you can make your changes upon (I know it may be wierd that you don't have a header file for this Graphics.cpp. But the truth is, you need to include it in your project.)

    //#include "Graphics.h"
    #include "matplotpp.h"

    extern double y[100];

    void Plot::DISPLAY()
    {
	// Use Examples ======================
	//debug1();
	//test();
	//creating_plot();
	//multiple_plots();
	//style_n_color();
	//multiple_axes();
	//Surface_n_Contours();
	//line_n_surface_3d();
	//create_slider();
	//animation();
	//advanced();
	
	// Create your own Plot =====================
	dvec lim(2);
	vector<double> x(100),y0(100), y1(100);
	for(int i=0;i<100;++i)
	{	x[i]=0.1*i;
		y0[i]=1+sin(x[i]);
		y1[i]=1+cos(x[i]);
	}

	// To create a layer 
	layer("My Plot",1);
	int hy = subplot(2,1,1);
	title("Plot");
	plot(x, y0);
	gca(hy);
	axis(0.0, 12.0, 0.0, 0.0); // range only on x
	text(2.0, 0.0, "Vertical text", true, "r");

	hy = subplot(2,1,2);
	
	plot(x, y0, 2, "g");
	gca(hy);
	axis(0.0, 12.0, 0.0, 0.0); // range only on x
	text(2.0, 0.0, "Vertical text", true, "r");
	//set(hy, "YScale", "log");

	// plot from remote data ==============
	/*dvec x;
	
	int n = sizeof y/ sizeof y[0];
	dvec y_vec(y, y + n);
	x=linspace(-2,2,n);
	int hh = layer("custom");
	set("YAxisLocation", "right");
	set("TickColor","r");
	ylabel("y label");
	set("YScale","log");
	plot(x,y_vec); set("o");*/
	
	text(0, 0.5, "text",true);
    }

### If you are more serious:

1. Unzip `GL Files.zip`
2. Copy `GL\` (in `GL Files\include\`) to Microsoft Visual Studio VC++ 's include directory (`C:\Program Files(x86)\Microsoft Visual Studio 12.0\VC\include\`)
3. Copy `glu32.dll`, `glut32.dll`, `opengl32.dll` files in `GL Files\dll` to Microsoft Visual Studio VC++ 's bin directory (`C:\Program Files(x86)\Microsoft Visual Studio 12.0\VC\bin\`)
4. Copy all `.lib` files in `GL Files\lib` to Microsoft Visual Studio VC++ 's lib directory (`C:\Program Files(x86)\Microsoft Visual Studio 12.0\VC\lib\`)
5. Open Microsoft Visual Studio 2013
6. In Project Properties, go to `Linker` > `Input`, in Additional Dependencies, add `opengl32.lib`, `glu32.lib`
7. In the project, make sure to include `gl2ps.h` and `gl2ps.c`. It works for me to add them to the project.
8. Also, add `matplotpp.cc` and `matplotpp.h` to the project. The right version for matplotpp can be found at https://code.google.com/p/matplotpp/
9. Demo code (also from https://code.google.com/p/matplotpp/). Put it in your main.cpp
10. This process works for me to set up an opengl project and use the matplotpp by `glut*` functions instead of using the very inflexible `Plot::DISPLAY()`

### Reference

Official site: https://code.google.com/p/matplotpp/

Documentation for matplotpp.h https://code.google.com/p/matplotpp/source/browse/matplotpp.h?r=5bdd61701f34ba3444ed0d2456eca79f17077c96