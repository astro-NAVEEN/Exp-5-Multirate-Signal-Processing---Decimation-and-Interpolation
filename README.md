# Multirate Signal Processing- Decimation and Interpolation
# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation
~~~scilab
clc;
clear;
clf;

// Parameters
N = 64;                 // Number of samples
M = 2;                  // Decimation factor
n = 0:N-1;

// Input discrete-time signal (f = 0.05 normalized)
x = sin(2 * %pi * 0.05 * n);

// Decimation (Downsampling by M)
y = x(1:M:$);
m = 0:length(y)-1;

// Magnitude Spectra
X = abs(fft(x));
fx = (0:length(x)-1) / length(x);

Y = abs(fft(y));
fy = (0:length(y)-1) / length(y);

// Plotting
subplot(2, 2, 1);
plot2d3(n, x);
title('Input Signal x[n]');
xlabel('Sample Index (n)');
ylabel('Amplitude');
xgrid();

subplot(2, 2, 2);
plot(fx, X, 'b');
title('Spectrum of Input Signal |X(f)|');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();

subplot(2, 2, 3);
plot2d3(m, y);
title('Decimated Signal y[n] (M = 2)');
xlabel('Sample Index (n)');
ylabel('Amplitude');
xgrid();

subplot(2, 2, 4);
plot(fy, Y, 'r');
title('Spectrum of Decimated Signal |Y(f)|');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();
~~~

# PROGRAM for Interpolation
~~~scilab
clc;
clear;
clf;

// Parameters
N = 32;                 // Number of samples
L = 2;                  // Interpolation factor
n = 0:N-1;

// Input discrete-time signal (f = 0.1 normalized)
x = sin(2 * %pi * 0.1 * n);

// Step 1: Upsampling (Insert L-1 zeros between samples)
y_up = zeros(1, L * length(x));
y_up(1:L:$) = x;

// Step 2: Low-Pass Anti-Imaging Filter (Hanning Window)
h = wfir('lp', 33, [0.5/L, 0], 'hn', [0, 0]);
y_int = L * filter(h, 1, y_up);   // Multiply by L to restore amplitude
m = 0:length(y_int)-1;

// Magnitude Spectra
X = abs(fft(x));
fx = (0:length(x)-1) / length(x);

Y_int = abs(fft(y_int));
fy = (0:length(y_int)-1) / length(y_int);

// Plotting
subplot(2, 2, 1);
plot2d3(n, x);
title('Input Signal x[n]');
xlabel('Sample Index (n)');
ylabel('Amplitude');
xgrid();

subplot(2, 2, 2);
plot(fx, X, 'b');
title('Spectrum of Input Signal |X(f)|');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();

subplot(2, 2, 3);
plot2d3(m, y_int);
title('Interpolated Signal y[n] (L = 2)');
xlabel('Sample Index (n)');
ylabel('Amplitude');
xgrid();

subplot(2, 2, 4);
plot(fy, Y_int, 'g');
title('Spectrum of Interpolated Signal |Y(f)|');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();
~~~




# OUTPUT and spectrum for Decimation

<img width="762" height="627" alt="image" src="https://github.com/user-attachments/assets/836170ae-5e56-4223-86f1-38e716e11936" />


# OUTPUT and spectrum for Interpolation

<img width="756" height="611" alt="image" src="https://github.com/user-attachments/assets/f0c82e47-a152-40f8-8c6e-43a8344bb3dd" />


# RESULT

Thus, decimation and interpolation operations on a discrete-time signal were performed, and their corresponding time-domain responses and frequency spectra were verified using Scilab.
