# Hardware Iteration 1
![Iteration 1](https://user-images.githubusercontent.com/535863/54455833-f57ee780-4719-11e9-8de6-ccf7157c520f.png)

We started the project from scratch, using a Raspberry Pi, a breakout board, and a plug-in AC-AC adapter, but due to the complexities of sampling voltage and current waveform at a sufficient sampling rate, proved insufficient for our needs. 


# Hardware Iteration 2 (Final)
![Iteration 2](https://user-images.githubusercontent.com/535863/54455501-39bdb800-4719-11e9-9e0d-252db1ef78da.png)

We used an emonPi which is an open-hardware Raspberry Pi and Arduino based energy monitoring unit, 1 clip-on CT sensor to monitor a single-phase AC circuit, and a plug-in AC-AC adapter to measure VRMS. The emonPi offering is a ATMega328 shield that allowed us to significantly increase the sampling rate to produce more accurate waveforms. 
We trained on several common household devices which include: 
* Hair dryer
* Induction cooktop
* Laptop
* Cell phone
* Hot water kettle
* LED digital picture frame
