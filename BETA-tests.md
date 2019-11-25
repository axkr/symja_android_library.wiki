If you would like to help testing the latest Symja engine in an Android app, please register as a Beta tester in the Google play store for this app:
- https://play.google.com/apps/testing/com.duy.calculator.free
- https://youtu.be/fqjuFEA848s

In the main menu of the app in the upper left corner choose the menu entry 
- **Programming**

In the "Console" of the **Programming** activity tab you can now evaluate a Symja expression with the **Run** button:

![ncalc_console](https://user-images.githubusercontent.com/3109793/67614228-6f4f7700-f7b9-11e9-8385-01fb9252a9a9.png | width=250)

In the "Document" tab you can search for example function calls and copy some example expressions:

![ncalc_document](https://user-images.githubusercontent.com/3109793/67614238-ac1b6e00-f7b9-11e9-90fb-97c2e870fc34.png | width=250)

The functions [Manipulate](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Manipulate.md), [Plot](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Plot.md), [ParametricPlot](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/ParametricPlot.md), [Plot3D](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Plot3D.md), [ListPlot](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/ListPLot.md), [ListLinePlot](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/ListLinePlot.md) show a graphical output if evaluated in the console.

The function [JSForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/JSForm.md) shows the JavaScript expression which is used to create the graphics output

The function [TreeForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/TreeForm.md) shows a math expression as a graph.

The function [Graph](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Graph.md) shows a graph from graph theory.

If you find a bug in the evaluation engine please add a new item in this project:
- https://github.com/axkr/symja_android_library/issues/new/choose

If you would like to improve the description of the functions or documentation, please add a pull request with the change of a markdown document in this folder:
- https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc
