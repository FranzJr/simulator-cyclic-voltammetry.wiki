# **USE IT (Just to learn about the simulation of cyclic voltammetry)**

0. Tools you need.
* Java 1.8 install in your computer

1. Download the next jar [/dist/voltammetry-1.0.0.jar](https://github.com/FranzJr/simulator-cyclic-voltammetry/tree/v1.0.0/dist/voltammetry-1.0.0.jar)

2. Open CMD or Terminal or Console depends of your operative system (Windows, Mac or Linux respectively)

3. Execute the next command (Take really attention to the folder you download the jar for the previous 1 step)
> java -jar voltammetry-1.0.0.jar

4. If all looking good you se the next line in the console
INFO 9201 --- [main] co.edu.unal.voltammetry.Application : Started Application in 2.501 seconds (JVM running for 2.89)

5. Go to http://localhost:8080/ and go to [https://github.com/FranzJr/simulator-cyclic-voltammetry/wiki/User's-Manual](user's manual).
![](https://github.com/FranzJr/simulator-cyclic-voltammetry/blob/master/images/9.png)

# **WORK ON IT (Code and improve the project)**

1. Abstract
This project allow the deploy in the localhost with Spring Boot, so can deploy without access to interne.
This project was develop on Java 8.
The process of the develop is two layers [FrontEnd|BackEnd] the layer [Access Data] don't use database that means the user can download the files [images,text] to his computer, but every step he need to do is necesary to upload the experimental data.
This project allow to student to experiment the basic principles of cyclic voltammetry but is necesary a theoric component.

2. What do you need to continue develop
The process of instalation of the next tools please check in the vendors of them to chek it out how to install.
* Maven 3.5.0 or upgrade
* JDK 1.8 or upgrade but 1.8.X
* Eclipse 4.7.0 or upgrade
* GIT 2 or upgrade (We are in github so at less you downloaded is no longer necesary but if you want to clone and change the code and make future changes you must to install it)

3. Open Eclipse and import maven project, then select the folder where you clone/download the project then open the project and import the project.

4. Open CMD or Terminal or Console depends of your operative system (Windows, Mac or Linux respectively)

  * ## Clean (For this step you required internet)
    * mvn clean install

  * ## Build && Run
    * mvn package && java -jar target/voltammetry-1.0.0.jar

  * ## Just run
    * java -jar target/voltammetry-1.0.0.jar

5. Go to http://localhost:8080/ and go to [https://github.com/FranzJr/simulator-cyclic-voltammetry/wiki/User's-Manual](user's manual).

# **ARCHITECTURE & DESIGN** (Continue of WORK ON IT)

1. FrontEnd

* Go to package src/main/resources there you can get all the resource for the frontend develop
* static
  * css
    * bootstrap.min.css
    * simulator.css
    * slick.css
  * img
    * loading.gif (Source: https://giphy.com/gifs/transparent-cute-5wJ8ZN7or1N1m)
    * progress.png (Source: http://sv-coding.ru/ by Sergey Vrenev Page: https://www.iconfinder.com/iconsets/pictograms-vol-2-3)
  * index.html (Home and unique page)
  * js (JavaScript Code)
    * actions (Code Project - feel free to improve)
      * buttons.js
      * fitting.js
      * log.js
      * plot.js
      * reader.js
      * simulator.js
    * bootstrap.min.js
    * gmap.js
    * highcharts (Source of plot charts JS)
      * exporting.js
      * highcharts.js
    * jquery.min.js
    * main.js
    * simulator.js
    * slick.min.js
    * tether.min.js
  * notifications
    * sweetalert.css
    * sweetalert.js
* templates
  * test.html

This project is build just one page and all the actions are execute in the same page.

2. BackEnd

* Go to the package src/main/java/co/edu/unal there you can get all the resource for the frontend develop

* voltammetry (Java Code)
  * Application.java (Run installer of SpringBoot)
  * controller (Controller with the access from frontend to backend : rest services SpringMVC)
    * VoltammetryController.java
  * dto (Data Trasnfer Objects to communicate the layers)
    * InputSimulationDto.java
    * ResponseDto.java
  * fitting (Sourcer of fitting java code)
    * MiCanvas.java
    * PolinomioRegresion.java
    * RegresionApplet2.java
  * simulator (Source of simulation java code)
    * Simulation.java