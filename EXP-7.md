# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1600" height="902" alt="image" src="https://github.com/user-attachments/assets/d58407fd-ab9d-48e6-8a58-36062988db4e" />
<img width="1487" height="1600" alt="image" src="https://github.com/user-attachments/assets/75060cb3-d3c8-4b3f-a89b-80d65ae0d340" />

# OUTPUT GRAPH :
<img width="1326" height="1446" alt="image" src="https://github.com/user-attachments/assets/75d36ab6-474e-424d-a992-1bd0e6f82720" />

# RESULT :
The FIR filter was designed using Rectangular window.
