# Laboratory Report for Lab 4 of BAE305 Spring 2024
# Lab 4 – Go Big: Operational Amplifiers
By: Kynady Thomas and Natalie Cupples

February 24, 2025

# Summary
The goal of this lab is to learn how to use different pieces of electronic testing equipment for future labs. To do this, we practiced generating and measuring resistance, voltage and capacitance using a Digital Multimeter, an oscilloscope, a Function Generator, and a Direct Current Power Supply. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki. At the end of this lab, we successfully operated different electronics and recorded data for various components.

# Materials DONE
*  A Bread Board
*  9 Resistors (1 k&Omega, 4.7 k&Omega, 8.2 k&Omega, 2 x 68 k&Omega, 150 k&Omega, 270 k&Omega, 330 k&Omega, and 1.5 M&Omega
*  2 Capacitors (1 nF and 100 nF)
*  An LM741 Op Amp
*  A 1 k&Omega trimmer potentiometer


# Assembly Procedures DONE

Part 1-Limits of Op Amps
1. Build the unity gain inverting op amp circuit shown in figure 2.
![image](https://github.com/user-attachments/assets/69256f20-b4fb-46f5-a6de-48678931748c)

   a) Drive the voltage divider with the positive and the negative voltage supplies. To collect Vo vs Vi data, adjust the potentiometer to change the input voltage. Take at least 9 Vi values as you change the output from negative to positive saturation points and record the results in a table.

   b) Create a graph showing the scattered points around the line for the expected gain.

2. Build the moderate gain inverting op amp circuit shown in figure 3. The function generator is connected to Vi and use the oscilloscope to plot Vi and Vo in channels 1 and 2, respectively.
![image](https://github.com/user-attachments/assets/eb1b08ba-613d-4dbf-b89f-9ed5b756279f)

   a) Measure and calculate the gain of the circuit using the oscilloscope.

3.Build the high-gain inverting op amp circuit displayed in figure 4. Repeat tests from step 2 and record the data.

![image](https://github.com/user-attachments/assets/e5b71f88-fdae-489f-a47a-57989c5ec5a8)

Part 2-Op Amps and Frequency Response
1. Build the circuit shown in figure 5.

![image](https://github.com/user-attachments/assets/754343f9-3b67-4561-ad3e-3246f04bed1c)

   a)Verify the the input and output voltages are the same. Connect the function generator to Vi and the oscilloscope to Vi and Vo to collect Vo vs. Vi data.

   b) Estimate the gain for this circuit. Increase the frequency to find the frequency limit. Record the limit.

2. Build the integrating op amp circuit shown in figure 6.
![image](https://github.com/user-attachments/assets/9e623e16-5e13-46ee-817b-c55ad5bbab15)

   a) Connect the function generator to observe the input and output wave forms for 10 kHz, 2Vp-p, sine, square, and triangle waves.

   b)Change the voltage and frequency to observe the differences. Note any differences found.

3. Build the differentiating op-amp circuit shown in figure 7. 
![image](https://github.com/user-attachments/assets/91f9b60a-f9b5-440c-a7da-acf71ab39416)

   a) Connect the function generator to observe and sketch the input and output waveforms for 1 kHz, v2Vp-p, sine, square, and triangle waves.

   b) Change the voltage and frequency to observe differences. Note any found.

# Test Equipment DONE
1. Digital Multimeter
2. Oscilloscope
3. Function Generator
4. 2 x DC Power Supply

# Test Procedures
* Determine the color code, expected resistance and tolerance, and maximum and minimum values. In addition, measure the resistance of the resistor using the DMM. Summarize the results in a table. 
* Measure the capacitance of each capacitor by first estimating the value and then measuring the actual value using the DMM.
* Plug in the D.C. Power Supply and turn it on. Identify the settings, knobs, and display values. Set the main output current to 0.25 A and set the voltage to +1.5V, then +7V, and then +12V. Measure each voltage using the DMM. 
* Repeat previous step in the 3.3/5V and 12V outputs.
* Connect a 10k resistor to the output of the Function Generator to produce a 2kHz sine wave of maximum amplitude and observe the signal using the oscilloscope. Measure the amplitude and frequency of the wave the following ways:
1. "Counting Squares" on the oscilloscope screen.
2. Using the moveable cursors on the oscilloscope.
3. Using the measurement features of the oscilloscope.
4. Using the DMM.

# Test Results

The results obtained for step 1 of this lab are shown in the table below.

**Table 1-Component Values Table**
|Component|Expected Value|Measured Value|
|----------|----------|
|R1|1.1 k&Omega|0.982 k&Omega|
|R2|4.7 k&Omega|4.661 k&Omega|
|R3|8.2 k&Omega|8.05 k&Omega|
|R4|68 k&Omega|66.8 k&Omega|
|R5|68 k&Omega|66.9 k&Omega|
|R6|150 k&Omega|147.8 k&Omega|
|R7|270 k&Omega|266.1 k&Omega|
|R8|330 k&Omega|326.1 k&Omega|
|R9|1.5 M&Omega|1.504 M&Omega|
|C1|1 nF|0.992 nF|
|C2|100 nF|98.9 nF|
   
2. The results obtained for step 2 of this lab are shown in the table below.

**Table 2-Vi and Vo Values Table**
|Vi (V)|Vo (V)|
|----------|----------|
|-15|14.25|
|-14|14.02|
|-12|12.03|
|-5|5.03|
|0|0.001|
|5|-5.002|
|12|-12.01|
|14|-13.63|
|15|-13.63|

3. The results obtained for step 3 of this lab are shown in the table below.

**Table 3-Voltages Connected to Power Supply**
|Expected Value (V)|Measured Value (V)|3.3/5V Output (V)|12V Output (V)|
|----------|----------|----------|----------|
|+1.5|1.503|5.18|11.99|
|+7|7.0|5.18|11.99|
|+12|12.0|5.18|11.99|

4. The results obtained for step 4 of this lab are shown in the table below.

**Table 4-Voltages Connected to Power Supply**
|Method of Measurement|Measured Amplitude (V)|Measured Frequency (kHz)|
|----------|----------|----------|
|Counting Squares|6.25|2.1|
|Moveable Cursors|6.56|2.27|
|Measurement Features|6.5|2.26|
|Fluke DMM|4.38|2.26|

# Discussion
We were able to determine that all resistors fell within the tolerance as shown in Table 1. We initially found that Resistor 1 did not fall within the tolerance due to the resistance in the cables of the DMM. However, after finding the resistance in the cables by connecting the leads of the DMM, we found that Resistor 1 fell within the tolerance. We also found that the electrolytic capacitor was unable to be measured using the DMM. We estimated it to be 1*10^-4 F, however, the DMM displayed an "Out of Range" message. We were able to determine that the meter on the D.C. Power Supply was approximately the same value that was measured by the DMM as shown in Table 3. However, we attributed this almost negligible difference to resistances in the cables of the DMM. The function generator was set to produce a 2kHz sine wave and was observed via oscilloscope. The amplitude and frequency of the sine wave were measure 4 ways, as outlined in Test Procedures. We found that the frequency measurement was relatively consistent (approximately 2.2 kHz). Methods 1-3 of measuring the amplitude of the sine wave were similar, but method 4 resulted in a slightly different value. The DMM uses RMS or root mean square to calculate amplitude. This means that the measured amplitude was divided by the square root of two, which resulted in a slightly lower value of 4.38V.

# Conclusion
In summary, all of the resistors fell in tolerance after taking into account the resistance in the cables of the DMM. Two of the four capacitors were measured to be what they were estimated to be. Capacitor 1 displayed an "out of range" message on the DMM when the measurement was taken. We discovered that the D.C. Power Supply supplies approximately the voltage and current that it is set to. We used four methods to determine the amplitude and frequency and found that the four methods produced similar measurements. Three of the four methods used to measure amplitude produced similar measurements with the other producing a smaller amplitude due to RMS. We found that using the measurement features on the oscilloscope was the most efficient way to measure amplitude and frequency.
