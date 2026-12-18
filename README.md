# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="1280" height="954" alt="image" src="https://github.com/user-attachments/assets/febae76a-7325-4af4-9362-ab3511c219f3" />


# CALCULATION
<img width="1280" height="1120" alt="image" src="https://github.com/user-attachments/assets/144b1228-53da-4df8-a185-74b539e6538a" />
<img width="1280" height="404" alt="image" src="https://github.com/user-attachments/assets/ebddf627-4964-4d4a-a1b2-ff36938a7772" />


# MODEL GRAPH
<img width="863" height="1280" alt="image" src="https://github.com/user-attachments/assets/76e46c91-9dc7-45a0-81bd-c97eadee2921" />
<img width="1280" height="818" alt="image" src="https://github.com/user-attachments/assets/62608ef8-aeb1-489d-a3f8-57f2e2678eb4" />


# RESULT
<img width="1280" height="659" alt="image" src="https://github.com/user-attachments/assets/bf1af4a6-6da5-4679-addc-8febfe5587a8" />

