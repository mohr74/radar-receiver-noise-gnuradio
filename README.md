# Radar Receiver Noise Sensitivity

An educational GNU Radio flowgraph that adds complex Gaussian noise to a baseband test tone and plots clean and noisy receiver inputs. The **Noise Amplitude** slider controls the simulated noise source; it is not a receiver noise figure in dB.

## Run

Install GNU Radio 3.10 or later, then open `Radar_Receiver_Noise_Sensitivity.grc` in GNU Radio Companion and click **Run**. Move **Noise Amplitude** to compare the clean and noisy traces.

## Slider examples

At noise amplitude `0.1`:

![GNU Radio receiver input at noise amplitude 0.1](images/radar_noise_0_1.png)

At noise amplitude `0.5`:

![GNU Radio receiver input at noise amplitude 0.5](images/radar_noise_0_5.png)

## Team

- Maher Gamal Owais
- Omar Ashraf Gipaly
- Alaa Mustafa Gomaa

## Project report

[Receiver Noise and Sensitivity (PDF)](docs/Receiver_Noise_and_Sensitivity.pdf)
