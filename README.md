# EXP 3B: IIR-CHEBYSHEV-FITER-DESIGN

## AIM: 

 To design an IIR Chebyshev filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): Fs = 8000;
```
Fc = 1000;
N = 4;
Rp = 1;
dp = 1 - 10^(-Rp/20);

H = iir(N, "lp", "cheb1", Fc/Fs, [dp dp]);

[mag, fr] = frmag(H, 1025);
f = fr * Fs;
k = 1 + round(Fc / f(2));

scf(1);
clf();

plot(f, mag, "b-", f(k), mag(k), "ro");
xtitle("Chebyshev Type I LPF", "Frequency (Hz)", "Magnitude");
xgrid();
disp(mag(k));
```

## PROGRAM (HPF): 
```Fs = 8000;
Fc = 1000;
N = 4;
Rp = 1;
dp = 1 - 10^(-Rp/20);

H = iir(N, "hp", "cheb1", Fc/Fs, [dp dp]);

[mag, fr] = frmag(H, 1025);
f = fr * Fs;
k = 1 + round(Fc / f(2));

scf(2);
clf();

plot(f, mag, "b-", f(k), mag(k), "ro");
xtitle("Chebyshev Type I HPF", "Frequency (Hz)", "Magnitude");
xgrid();
disp(mag(k));
```
## PROGRAM (BPF):

```
Fs = 8000;
F1 = 1000;
F2 = 2000;
N = 4;
Rp = 1;
dp = 1 - 10^(-Rp/20);

H = iir(N, "bp", "cheb1", [F1 F2]/Fs, [dp dp]);

[mag, fr] = frmag(H, 1025);
f = fr * Fs;
k = 1 + round([F1 F2] / f(2));

scf(3);
clf();

plot(f, mag, "b-", f(k), mag(k), "ro");
xtitle("Chebyshev Type I BPF", "Frequency (Hz)", "Magnitude");
xgrid();
disp(mag(k));
```
## PROGRAM (BSF): 
```
Fs = 8000;
F1 = 1000;
F2 = 2000;
N = 4;
Rp = 1;
dp = 1 - 10^(-Rp/20);

H = iir(N, "sb", "cheb1", [F1 F2]/Fs, [dp dp]);

[mag, fr] = frmag(H, 1025);
f = fr * Fs;
k = 1 + round([F1 F2] / f(2));

scf(4);
clf();

plot(f, mag, "b-", f(k), mag(k), "ro");
xtitle("Chebyshev Type I BSF", "Frequency (Hz)", "Magnitude");
xgrid();
disp(mag(k));
```
## OUTPUT (LPF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1c47b4c3-a069-423f-973b-b7397a192661" />


## OUTPUT (HPF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/b71003f5-f9da-4721-89ef-b968fb63c36b" />


## OUTPUT (BPF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/8bd76c6a-fa77-4729-a03d-f8fcf7593658" />


## OUTPUT (BSF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/9459daee-e28e-4c5e-aea3-6f7db6d057ba" />


## RESULT: 
Thus, the IIR Chebyshev Type I low-pass, high-pass, band-pass and band-stop filters were designed, and their magnitude responses were numerically verified with 1 dB passband ripple.
