**Basic Use:**  

![low power experimental laser](http://i.imgur.com/mXz95LS.png)

1) Set up your laser as shown in the image. Make sure that the Camera Laser unit abuts the particle accelerators and that the particle accelerators are connected to power. (note: you can end up with multi-million EU shots very easily so having a minimum of 512EU/T on hand is recommended - though not necessary).  Additionally, ensure that you have advanced computers underneath both your monitor and camera laser unit.   

2)  Right click on the computer under your laser and type:  

         lua                                              | this gives you a command prompt of sort. 
         peripheral.call("top","freq",45000)              | This sets the laser to a very pretty red Color. 
         peripheral.call("top","camFreq",123)             | This sets the camera frequency. 

3) Right click on the computer beneth your monitor and type: 

         lua                                              | This gives you the command prompt again. 
         peripheral.call("top","freq", 123)               | The frequency has to match previous. 

4) Right click on the monitor and go to town. (Don't shoot anything too close, you will lose the laser block)

         
**Simple Laser Code**

A simple laser code, enabling remote aiming via Laser/Cam and Monitor. Code assumes connected wired network above Computer.

![Simple Laser Setup](http://s14.postimg.org/oee0ziqu9/2015_08_03_16_31_44.png)

**Standard Laser Program**
> peripheral.wrap("top")
  peripheral.call("laser_number", "freq", 266)
  peripheral.call("laser_number", "camFreq", frequency_number)

**Monitor Program**

> m = peripheral.wrap("top") ---Assumes Monitor is above Computer
  m.freq(frequency_number)

