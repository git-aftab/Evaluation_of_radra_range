<h1>Evaluation of Radar Range</h1>

<h3>Aim:</h3>
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.

<h3>Theory:</h3>
The Radar Range Equation is a fundamental relation used in radar system design to determine the maximum range at which a radar can detect a target. It is expressed as:

<img width="668" height="728" alt="RadarRECORD" src="https://github.com/user-attachments/assets/63b7b27e-15c6-4b5e-a969-7cd1cc535c66" />

<h3>Procedure</h3>
1)Set Up the Scilab Environment: Open Scilab software and create a new script file (.sce).
2)Define the Input Parameters: Specify the transmitted power, transmitter and receiver gains, operating frequency, radar cross section, and minimum detectable power.
3)Compute the Wavelength: Calculate wavelength using the speed of light and operating frequency. 
4)Implement the Radar Range Equation: Use Scilab’s mathematical functions to compute the maximum radar range based on the formula. 
5)Execute the Script: Run the program to obtain and display the maximum radar range. 

#Code
```
 clc
 clear all
 Pt = 1e6
 Gt = 30
 Gr =30
 lambda = 0.03
 sigma = 1
 L =1
 R=logspace(1,5,1000)
 Pr = (Pt * Gt * Gr * lambda^2 * sigma) ./ ((4 * %pi)^3 * R.^4 * L)
 figure(1)
 plot(Pr)
 Pt_values = logspace(3,7,500)
 Pr_vs_Pt = (Pt_values * Gt * Gr * lambda^2 * sigma) ./ ((4 * %pi)^3 * (1e4)^4 * L)
 figure(2)
 plot(Pr_vs_Pt)
 G_values = linspace(1,50,500)
 Pr_vs_G = (Pt * (G_values.^2) * lambda^2 * sigma) ./ ((4 * %pi)^3 * (1e4)^4 * L)
 figure(3)
 plot(Pr_vs_G)

```

<h3>Tabulation</h3>
![WhatsApp Image 2025-12-05 at 12 02 30_a2caad5b](https://github.com/user-attachments/assets/f5d04c82-7f16-4e5f-ad67-e373f2012d4f)


<h3>Result</h3>
Thus, the maximum range of a radar system using the Radar Range Equation is calculated and verified through Scilab programming.
