# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1600" height="1441" alt="image" src="https://github.com/user-attachments/assets/3610e08e-8ec5-45c3-97cb-72c40e55c288" />
<img width="1283" height="1600" alt="image" src="https://github.com/user-attachments/assets/28db49e0-fc8f-453f-a1ae-52522ff25f23" />

# OUTPUT GRAPH :
<img width="1310" height="1344" alt="image" src="https://github.com/user-attachments/assets/4bf16fe3-ba49-4551-86ce-688755f8a7e3" />

# RESULT :
The FIR filter was designed using Hamming window .

