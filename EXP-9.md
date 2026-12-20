# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1600" height="1414" alt="image" src="https://github.com/user-attachments/assets/7c514a3f-5412-4816-a5f6-ef3e312df2dd" />
<img width="1880" height="3040" alt="image" src="https://github.com/user-attachments/assets/c03e4968-3ec5-4ad9-a398-b4a55aaebf20" />

# OUTPUT GRAPH :
<img width="1248" height="1116" alt="image" src="https://github.com/user-attachments/assets/048ec03f-526d-430b-a67c-17f14dab6c98" />

# RESULT :
The FIR filter was designed using Hanning window.
