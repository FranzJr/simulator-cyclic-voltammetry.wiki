How to use.

1. Make some experiments in the lab, then you get some file with the data you get from the experiments.
2. Execute the jar and go to http://localhost:8080/ 
3. Click on the button [Load File]. ![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/2.png)
* **Setup the file**
  * Point Separator: Separator to split the [x,y]
    ** Validation -> Allow one character 
    ** Default -> [,] COMA
  * Decimal Separator: Separator to get decimal part [100.89]
    ** Validation -> Allow one character 
    ** Default -> [.] POINT
  * Ignore Errors: If yes is check means will ignore all the points or lines who aren't correct
    ** Default -> [yes|no]
  * Load File: Load file with the previous setup
  * Cancel: Hide the modal, nothing hapened
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/3.png)
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/3.1.png)
4. Select the file who get in the step 0.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/4.png)
5. Waiting for the process of read the file and plot the data.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/5.png)
6. Analyze the chart.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/6.png)
7. Click the [Simulation Button] in the bottom.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/7.png)
* **Setup the data**
  * Rate Constant k / cms-1: 
        ** Default -> 0.1
  * Concentration of Redox Spieces c / mM
        ** Default -> 1.0
  * Diffusion Constant D / cm2s-1
        ** Default -> 1.0E-5
  * Scan Rate v / mVs-1
        ** Default -> 80
  * Upper Potential Vu / mV ( > 200 mV )
        ** Default -> 400.0
  * Lower Potential Vl / mV
        ** Default -> -400.0
  * Cycle Number ( 1 - 3 )
        ** Default -> 1
  * Click the button [Play Simulation Button]
8. Waiting for the process to simulated the data. 
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/8.png)
9. Compare and analyze the chart.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/9.png)
10. [Optional] Click the [Nonlinear Least Squares Fitting Button] in the bottom. 
* Then click to [Play Fitting Button]
* Waiting for the process to adjust the points
* See the results when the chart is plot.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/10.png)
11. [Optional] You can see the log or hide clicking the [Log Button] in the bottom.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/11.png)
12. [Optional] Download the chart, you can download the chart in [PNG, JPEG, PDF and SVG formats] also you can print.
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/12.png)