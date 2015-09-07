# Electrical characteristics

## IO dynamic characteristics

Measurement conditions:
* **DC supply:** 5V, Rigol DP832
* **Coupling:** DC
* **Bandwidth limitation:** None
* **Time base:** 5ns/div
* **Vertical range:** 1V/div
* **Probe setting:** 10X, 150MHz bandwidth

<img src="https://github.com/fmalpartida/SAV-MAKER-I/blob/master/images/performance/IO_OUT_RISE.jpg" alt="IO output" width="500">

* **Raise time**: 3.7ns

Slight overshot due to impedance mismatch.

## Supply characteristics

### 5V Supply

#### 5V rail
Measurement conditions:
* **DC supply:** 5V, Rigol DP832
* **Coupling:** AC
* **Bandwidth limitation:** 20MHz
* **Time base:** 20ns/div
* **Vertical range:** 10mV/div
* **Probe setting:** 10X, 150MHz bandwidth

<img src="https://github.com/fmalpartida/SAV-MAKER-I/blob/master/images/performance/5V_SUPPLY_NOISE.jpg" alt="5V rail noise" width="500">

* **Time base:** 10ms/div

<img src="https://github.com/fmalpartida/SAV-MAKER-I/blob/master/images/performance/5V_SUPPLY.jpg" alt="5V rail noise" width="500">

#### Analog rail

* **Time base:** 20s/div

<img src="https://github.com/fmalpartida/SAV-MAKER-I/blob/master/images/performance/ANALOG_SUPPLY.jpg" alt="Analog Supply rail" width="500">

Background noise

<img src="https://github.com/fmalpartida/SAV-MAKER-I/blob/master/images/performance/ANALOG_SUPPLY_NOISE.jpg" alt="Analog supply background noise" width="500">

### 3V Supply

On-board 3.3V generated supply

* **DC supply:** 5V, Rigol DP832
* **Coupling:** AC
* **Bandwidth limitation:** 20MHz
* **Time base:** 20ns/div
* **Vertical range:** 10mV/div
* **Probe setting:** 10X, 150MHz bandwidth

<img src="https://github.com/fmalpartida/SAV-MAKER-I/blob/master/images/performance/3V_SUPPLE_NOISE.jpg" alt="3.3V supply" width="500">