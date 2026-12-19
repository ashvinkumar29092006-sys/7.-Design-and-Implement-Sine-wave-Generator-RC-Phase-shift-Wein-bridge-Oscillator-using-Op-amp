# 7.-Design-and-Implement-Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillator-using-Op-amp
**Aim:**
To design and implement Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillato-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,3.3K,1.5K,33K,15K,1MΩ	2
7.	Capacitor	0.1 µF	3
8.	Connecting wires and probes	As required	


**THEORY:**

**RC PHASE SHIFT OSCILLATOR**

RC phase shift oscillator produces 360° of phase shift in two parts. Firstly,each and every RC pair in the feedback network produces 60° phase shift and totally there were three pairs, thus producing 180° Phase shift and secondly, the feedback input is given to the inverting terminal of op-amp to produce another 180° phase shift and a total phase shift of 360°.
The frequency of oscillation is given by fo = 1 /  6 (2RC ).If an inverting amplifier is used, the gain must be atleast equal to 29 to ensure the oscillations with constant .

**WIEN BRIDGE**

A bridge circuit with two components connected in series and parallel combination is used to archived the required of phase shift of 0o. When the bridge is balanced the phase shift of 0o is achieved and the feedback signal is connected to the positive terminal; of Op-amp. So the Op-amp is acting as a non-inverting amplifier and the feedback network do not provide any phase shift.
The frequency of oscillation is given by fo = 1/2πRC
 

**DESIGN:**

**RC PHASE SHIFT OSCILLATOR**

fo = 1 /  6 (2RC) Rf  29 R1
C = 0.01F, fo = 200 Hz.
R = 1 /  6 (2  f C ) = 3.3 k
Therefore, Choose R = 3.3k
To prevent loading,
R1  > 10 R
R1 =10 R = 33 k.
Rf = 29R1=1MΩ


**WIEN BRIDGE OSCILLATOR**

Select frequency f0 = 1KHz
fo = 1/2πRC
A = 1+(Rf / R1) = 3.
To find R & Rf.
Therefore Rf = 2R1 & assume C = 0.1μf & find R from
R=1/2πfC
=1/2*3.14*1*103*0.1*10-6
= 1.59KΩ.
Assume R1 = 10R & find Rf from Rf = 2R1
Therefore R1 = 1.5K *10=15KΩ
Rf = 15K *2=30KΩ


**PROCEDURE:**

1.	Connect the circuit as shown in fig. With the design values.
2.	Observe the output waveforms using a DSO.For obtaining sine wave adjust Rf.
3.	Measure the output wave frequency and amplitude.


  **CIRCUIT DIAGRAM**(RC)

  
<img width="375" height="337" alt="image" src="https://github.com/user-attachments/assets/ae5285d6-8efe-4a00-92d8-88f4a626842b" />


  **MODEL GRAPH:**

  <img width="397" height="192" alt="image" src="https://github.com/user-attachments/assets/6be03ebd-de62-4b7b-ad16-1d40123654c7" />



  **TABULATION:**
  

  <img width="425" height="170" alt="image" src="https://github.com/user-attachments/assets/de7014fd-e57e-4d18-9cb1-2d9f0137b981" />

  
  **graph**

  
  <img width="485" height="266" alt="image" src="https://github.com/user-attachments/assets/58deca3a-aff3-49bc-8f05-52e0613e9daa" />


  
  **CIRCUIT DIAGRAM**(WEIN)

  <img width="402" height="352" alt="image" src="https://github.com/user-attachments/assets/36eb843b-232f-4fee-b6dd-7a9adaaa252e" />



  **MODEL GRAPH:**
  

<img width="455" height="191" alt="image" src="https://github.com/user-attachments/assets/3be4dd8f-addd-481d-94e8-fc2b94a54a51" />

  **TABULATION:**
  

  <img width="465" height="150" alt="image" src="https://github.com/user-attachments/assets/0c4c2f1c-8118-40c2-937e-99c38acada4c" />

  **graph**

<img width="485" height="342" alt="image" src="https://github.com/user-attachments/assets/d7c6f1fb-67eb-4a87-ad54-5eb68d3c0ac9" />



**RESULT:**
Thus a RC Phase Shift and Wien Bridge oscillators designed and tested using op-amp IC 741.
 

