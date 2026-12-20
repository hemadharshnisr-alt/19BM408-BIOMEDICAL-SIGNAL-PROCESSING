# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1419" height="1600" alt="image" src="https://github.com/user-attachments/assets/b20d731f-9cd5-42dc-a055-cc3695d1b1ab" />
<img width="2044" height="3368" alt="image" src="https://github.com/user-attachments/assets/2f898306-76ee-426d-a37d-0dc02974733d" />

# OUTPUT GRAPH :
<img width="2094" height="2928" alt="image" src="https://github.com/user-attachments/assets/460f7238-1f2d-4140-b991-455944260597" />
<img width="1810" height="2906" alt="image" src="https://github.com/user-attachments/assets/7fe6a443-3c04-4526-9d35-30f9bf584adf" />


# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



