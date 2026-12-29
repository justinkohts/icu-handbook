---
title: Pacing
weight: 80
---

## Overview
**Temporary epicardial pacing wires** are often placed during cardiac surgery and connected to an external pulse generator. Atrial and/or ventricular pacing wires may be placed.

The principles of pacing also apply to temporary transvenous pacing. Pacing improves cardiac output by optimizing heart rate and AV synchrony.



## Indications
- **Bradyarrhythmias:** sinus bradycardia, sinus node dysfunction, and high-grade AV block.
- **Hemodynamic optimization:** increasing heart rate and restoring AV synchrony, particularly in patients with junctional rhythms or low cardiac output.
- **Tachyarrhythmias:** atrial overdrive pacing in selected supraventricular tachyarrhythmias.

## Pacing Modes
Pacemakers follow the NASPE/BPEG Generic (NBG) Pacemaker Code (revised in 2002). In Waikato ICU, the following are commonly-encountered modes.

| Mode | Description | Clinical application | Advantages | Disadvantages |
|---|---|---|---|---|
| AAI | Atrial demand pacing | <ul><li>Bradycardia with intact AV conduction.</li></ul> | <ul><li>Preserves AV synchrony.</li><li>Physiological ventricular activation.</li></ul> | <ul><li>No ventricular support if AV block develops.</li></ul> |
| VVI | Ventricular demand pacing | <ul><li>AV block.</li><li>Bradycardic AF.</li><li>Backup pacing.</li></ul> | <ul><li>Simple, reliable ventricular rate support.</li><li>Suitable in AF.</li></ul> | <ul><li>Loss of AV synchrony.</li><li>Ventricular dyssynchrony.</li></ul> |
| DDD | Dual-chamber pacing and sensing | <ul><li>Bradycardia.</li><li>AV block requiring AV synchrony.</li></ul> | <ul><li>Preserves AV synchrony.</li><li>Tracks physiological increases in atrial rate.</li></ul> | <ul><li>Atrial tachyarrhythmia tracking.</li><li>Pacemaker-mediated tachycardia.</li><li>Requires reliable sensing in both chambers.</li></ul> |
| AOO / VOO / DOO | Asynchronous pacing | <ul><li>Emergency pacing when sensing is unreliable</li></ul> | <ul><li>Prevents pacing inhibition due to oversensing.</li></ul> | <ul><li>Risk of R-on-T-induced VT/VF with ventricular pacing.</li></ul> |

## Pacemaker Settings
| Parameter | Description | Usual setting |
|---|---|---|
| Rate (bpm) | Minimum pacing rate | According to hemodynamic requirements |
| Output (mA) | Current delivered to stimulate the myocardium | Twice the capture threshold |
| Sensitivity (mV) | Minimum electrical signal detected by the pacemaker | Half the sensing threshold |
| AV delay (ms) | Interval between atrial and ventricular activation during sequential pacing | Initially 150–200 ms; optimize according to hemodynamics |

**Important principles:**
- **Increasing mA** increases the strength of the pacing stimulus.
- **Increasing mV** makes the pacemaker less sensitive.
- **Decreasing mV** makes the pacemaker more sensitive.


## Pacing Checks
Pacing function should be assessed on admission, once per shift, and following deterioration in pacing performance. These will minimize the requirement to troubleshoot the pacemaker later on.

### Underlying Rhythm
- Gradually reduce the pacing rate to reveal the underlying rhythm.
- Assess rate, rhythm, AV conduction, and hemodynamic tolerance.
- Avoid abruptly discontinuing pacing.

### Sensing Threshold
- Reduce the pacing rate below the intrinsic heart rate.
- Increase the mV setting until sensing is lost, then decrease until consistent sensing returns.
- Set the sensitivity to approximately half the sensing threshold.

### Capture Threshold
- Increase the pacing rate above the intrinsic heart rate.
- Reduce the output until capture is lost, then increase until consistent capture returns.
- Set the output to approximately twice the capture threshold.



## Troubleshooting Pacing Abnormalities
### General Troubleshooting Principles
- **Patient:** assess hemodynamic stability and correct reversible physiological abnormalities.
- **Monitoring:** review ECG, arterial waveform, and pacing box indicators to assess sensing and capture.
- **Equipment:** check pacing settings, battery, connections, and wire integrity.
- **Imaging:** consider CXR for suspected wire displacement and echocardiography for unexplained pacing dysfunction or hemodynamic deterioration.

{{< callout type="warning" >}}
If reliable pacing cannot be maintained, arrange alternative pacing (transcutaneous or transvenous). **Asynchronous pacing (e.g. DOO)** can be used as a temporary emergency measure
{{< /callout >}}

### Output Problems

#### Failure to Pace (Output Failure)
**Recognition:** Absence of pacing spikes despite an indication for pacing (e.g. intrinsic HR below the programmed rate).

![Failure to pace](/images/special-populations/cardiothoracic-surgery/pacing_failure_to_pace.jpg)

| Category | Causes | Management |
|---|---|---|
| Pacing settings | <ul><li>Inappropriate pacing mode or rate.</li><li>Oversensing resulting in pacing inhibition.</li></ul> | <ul><li>Review pacing mode and rate.</li><li>Assess for oversensing.</li><li>Adjust sensitivity (increase mV) if necessary.</li><li>Increase output (mA) to maximum.</li></ul> |
| Equipment and pacing wires | <ul><li>Loose connections, damaged cables, or disconnected pacing wires.</li><li>Battery depletion or pulse generator malfunction.</li></ul> | <ul><li>Check connections, cables, and wire integrity.</li><li>Check battery and pulse generator function.</li><li>Replace faulty components if necessary, with backup pacing available.</li></ul> |

If conventional troubleshooting fails, the following **temporary measures** may be tried.
- **Reversing the polarity** of bipolar pacing wires.
- **Conversion to unipolar** pacing using a functioning epicardial electrode as the cathode and a skin or subcutaneous return electrode as the anode.


#### Failure to Capture
**Recognition:** Pacing spikes present with no myocardial depolarization (P wave for atrial pacing or QRS complex for ventricular pacing).

![Failure to capture](/images/special-populations/cardiothoracic-surgery/pacing_failure_to_capture.jpg)


| Category | Causes | Management |
|---|---|---|
| Pacing settings | <ul><li>Inadequate pacing output</li></ul>  | <ul><li>Increase output (mA).</li><li>Reassess capture threshold once stable.</li></ul> |
| Equipment and pacing wires | <ul><li>Wire displacement or deterioration.</li><li>Poor electrode-myocardial contact.</li><li>Loose connections or damaged cables.</li></ul> | <ul><li>Check connections, cables, and wire integrity.</li><li>Replace cables if necessary.</li><li>Consider imaging (e.g. CXR) if wire displacement is suspected.</li><li>Consider echocardiography to assess for pericardial effusion or tamponade.</li></ul> |
| Physiological | <ul><li>Myocardial edema, inflammation, or fibrosis.</li><li>Myocardial ischemia.</li><li>Hyperkalemia, hypoxia, acidemia, or hypothermia.</li></ul> | <ul><li>Correct reversible physiological abnormalities.</li></ul> |

{{< callout type="warning" >}}
Intermittent failure to capture can occur because capture thresholds fluctuate throughout the respiratory cycle, particularly when the programmed output is close to the capture threshold.
{{< /callout >}}

### Sensing Problems

#### Undersensing - Failure to Sense
**Recognition:** Failure to detect intrinsic cardiac depolarization, resulting in inappropriate pacing spikes despite intrinsic electrical activity.

![Undersensing](/images/special-populations/cardiothoracic-surgery/pacing_undersensing.jpg)

| Category | Causes | Management |
|---|---|---|
| Pacing settings | <ul><li>Inadequate sensitivity (mV setting too high).</li></ul> | <ul><li>Increase sensitivity (**decrease the mV**).</li><li>Reassess the sensing threshold.</li></ul> |
| Equipment and pacing wires | <ul><li>Wire displacement or deterioration.</li><li>Poor electrode-myocardial contact.</li><li>Loose connections or damaged cables.</li></ul> | <ul><li>Check connections, cables, and wire integrity.</li><li>Replace cables if necessary.</li><li>Consider imaging (e.g. CXR) if wire displacement is suspected.</li></ul> |
| Physiological | <ul><li>Low-amplitude intrinsic electrical signals.</li><li>Myocardial edema, inflammation, fibrosis, or ischemia.</li></ul> | <ul><li>Optimize sensitivity settings.</li><li>Correct reversible physiological abnormalities.</li></ul> |

#### Oversensing
**Recognition:** Inappropriate **inhibition of pacing** due to the detection of electrical signals other than the intended intrinsic cardiac depolarization.

![Oversensing](/images/special-populations/cardiothoracic-surgery/pacing_oversensing.jpg)


| Category | Causes | Management |
|---|---|---|
| Pacing settings | <ul><li>Excessive sensitivity (mV setting too low).</li></ul> | <ul><li>Reduce sensitivity (**increase the mV**).</li><li>Reassess the sensing threshold.</li></ul> |
| Equipment and pacing wires | <ul><li>Loose connections or damaged cables.</li><li>Electromagnetic interference.</li></ul> | <ul><li>Check connections, cables, and wire integrity.</li><li>Replace cables if necessary.</li><li>Identify and eliminate sources of interference.</li></ul> |
| Physiological | <ul><li>Skeletal muscle activity (e.g., shivering).</li><li>Inappropriate sensing of other cardiac signals (e.g. T waves).</li></ul> | <ul><li>Optimize sensitivity settings.</li><li>Correct reversible causes (e.g. shivering).</li></ul> |

### Inappropriately Rapid Pacing
**Recognition:** Unexpectedly rapid paced ventricular rate. 

This could be due to inadvertent programming, tracking of a rapid atrial rhythm, or pacemaker-mediated tachycardia.

| Mechanism | Causes | Management |
|---|---|---|
| Pacing settings | <ul><li>Excessively high programmed pacing rate.</li></ul> | <ul><li>Review and reduce the programmed pacing rate.</li></ul> |
| Atrial tracking | <ul><li>Tracking of atrial tachyarrhythmias (e.g. AF or atrial flutter) in DDD mode.</li></ul> | <ul><li>Change to a nontracking mode (e.g. VVI or DDI).</li><li>Treat the underlying atrial arrhythmia.</li></ul> |
| Pacemaker-mediated tachycardia ('endless loop tachycardia') | <ul><li>Retrograde ventriculo-atrial conduction resulting in repetitive atrial sensing and ventricular pacing.</li><li>Usually occurs in dual chamber pacemakers in DDD mode.</li></ul> | <ul><li>Change to a nontracking mode (e.g. VVI or DDI).</li><li>Increase the postventricular atrial refractory period (PVARP).</li></ul> |



## Weaning and Removal
- Gradually reduce the pacing rate to assess the underlying rhythm and hemodynamic tolerance.
- Transition to backup pacing or consider permanent pacing if conduction abnormalities persist.
- Review coagulation and antithrombotic therapy before wire removal (note this is usually done on the ward).

{{< callout type="warning" >}}
Unexplained hypotension following wire removal should prompt urgent assessment for cardiac tamponade.
{{< /callout >}}

## Complications
- **Pacing malfunction:** failure to pace, capture, or sense.
- **Arrhythmias:** R-on-T-induced VT/VF, pacemaker-mediated tachycardia.
- **Mechanical:** myocardial injury, bleeding, cardiac tamponade.
- **Others:** infection, extracardiac stimulation, retained wires.


## Resources
- {{< badge content="Review" color="purple" >}} Reade (2007) [Part 1](https://pubmed.ncbi.nlm.nih.gov/17300304/) and [part 2](https://pubmed.ncbi.nlm.nih.gov/17381573/) which describe methods of temporary pacing and troubleshooting them.
- {{< badge content="Review" color="purple" >}} [Gillham & Barr (2023):](https://pubmed.ncbi.nlm.nih.gov/37600212/) Review article outlining the use of pacing after cardiac surgery, pacemaker checks, and troubleshooting.
- {{< badge content="Review" color="purple" >}} [Safavi-Naeini & Saeed (2016):](https://pubmed.ncbi.nlm.nih.gov/27777525/) Review article on troubleshooting pacemaker problems, including example images.
