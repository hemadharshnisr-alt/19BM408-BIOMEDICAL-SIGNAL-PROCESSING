# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:
<img width="810" height="948" alt="image" src="https://github.com/user-attachments/assets/1cf6596f-4a64-4c6c-81a5-6236ef2bd75f" />
<img width="837" height="897" alt="image" src="https://github.com/user-attachments/assets/79a92e9f-79f2-4e97-9783-18a21fa5cf70" />

# OUTPUT GRAPH:
<img width="874" height="1074" alt="image" src="https://github.com/user-attachments/assets/d8088e2b-733f-423c-b367-b54adc42c2cf" />
<img width="851" height="1217" alt="image" src="https://github.com/user-attachments/assets/3d67dc04-33e8-4e89-85b9-8763bfad5251" />

# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



