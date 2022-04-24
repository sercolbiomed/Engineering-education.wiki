# Preliminary notes
1. These instructions are exclusive to Neurovirtual's software BWAnalysis.
2. This document is intended for Neurologists and/or EEG technicians that want to perform mapping for their EEG or aEEG Exams.
3. At the end of this tutorial you will be able to create EEG mapping diagrams using digital analysis.

# Background

| Information type | Description |
 --- | ---
| **What is EEG Digital analysis?**| Thee EEG Digital analysis is a tool that translates the EEG traces into a chart. This visual representation helps to better understand the brain's activities by region, type of waves, or intensity.|
| **How to create an EEG Digital analysis Map?** | To create an EEG Digital analysis map it is required to have a recorded EEG study and BWAnalysis installed on the computer. |
| **What kind of digital analysis can be created?** | BWAnalysis can create up to 9 different charts with customizable filters, montages, EEG references points, monochromatic or color patterns, and more.|
| **What is FFT?** | A FFT or _Fast Fourier Transform_ is an algorithm that translates a vector from the time domain into the frequency domain.|


_**Note:** BWAnalysis only works on Windows OS._


_**Note 2:** EEG Digital analysis is only available from BWA 1.97_


# EEG Digital Analysis
## Summary
_Here you can find  the instructions on how to generate an EEG map using the Digital analysis tool for the software BWAnalysis._
## Detailed Overview
_BWAnalysis EEG Digital analysis tool has multiple parameters to be used, in this section, you can find a description of each of the parts. It is important to mention that the tool results has parameters that affect the cosmetics of the _

### Types of charts: BWAnalysis counts with 10 types of charts. 

* **Spectrum analysis:** This graphic displays which channels had the biggest response on a particular frequency. The chart displays a 3 axis graphic. On the X-axis is the frequencies value in Hz. On the Y-axis is the channel analyzed. On the Z-axis is the amplitude in uV (microvolts). 

![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Spectrum%20Analysis%20EEG.jpg)

* **Histogram:** This graphic displays a histogram; each column represents one of the types of brain waves (Alfa, Beta-1, Beta-2, Beta-3, Delta, and Theta). The bars display what percentage of each signal is present on each of the channels displayed
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Histogram%20Analysis.jpg) 

* **Spectral Difference:** The chart shows a comparison of brain activity between 2 different channels. Each graphic has a frequency scale and 3 traces: each blue trace is assigned to the channel, the red trace displays which channels and on which frequency there was more activity.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Spectral%20Difference%20Analysis.jpg)

* **Propagation:** The diagram displays a 2 seconds trace. The signal is divided into 16 segments of 0.125  seconds. On the left side, the EEG signals are shown and each segment is marked using the dotted lines. On the right side of the screen, the brain activity is shown graphically so it can be identified the spot where a specific event is occurring. The color scale on the right side indicates the voltage values in uV. This montage allows changing the montage to visualize different schemes.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Propagation%20Analysis.jpg)

* **Positional:**  The diagram displays the 2 seconds trace of the period selected. All the channels are organized as they would be physically located. Each trace is using the REF channel as a reference.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Positional%20Diagram.jpg) 

* **Topography:** the chart is divided into 2 sections. The upper section indicates the percentage of activity per wave type (Delta, Theta, Alpha, Beta-1, Beta-2, and Beta-3). The percentage is indicated using the color scale on the right side of the chart.
The lower section shows the uV values per wave type (Delta, Theta, Alpha, Beta-1, Beta-2, and Beta-3). The uV value is indicated using the color scale on the right side of the chart.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Topography%20Diagram.jpg) 

* **Average amplitude:**  The chart is divided into 2 sections; First, the brain chart section indicates the overall uV measurement per region. The value can be read using the color scale on the right side of the chart. 
The histogram section indicates the percentage of activities per wave(Delta, Theta, Alpha, Beta1, Beta2, and Beta3). The chart analyzes and combines all the channels described on the lower part of the histograms. 
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Average%20Amplitude%20Diagram.jpg)

* **Map by frequencies:** The chart indicates the brain's activity in uV by frequencies.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Frequencies%20Analysis.jpg)

* **CSA Spectrum**: The chart shows the peaks of activities by the types of brain waves (Alfa, Beta-1, Beta-2, Beta-3, Delta, and Theta). All the channels are organized as they would be physically located.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/Compressed%20Spectrum%20Array.jpg)


# How to generate an EEG digital analysis map?
_In this section provide an example of how to generate an EEG Digital Analysis Map._
## Task
Create one or multiple EEG digital Analysis maps, save the maps as an image file, and add one or multiple EEG Digital analysis maps to a report
### Prerequisites
To perform an EEG Digital analysis map it is required:
* To have BWAnalysis installed.
* To have an EEG study.
* To have Microsoft word installed.
### Steps 
1. **Selecting the periods:** BWAnalysis allows to select 2-seconds periods for the EEG digital analysis. Identify the sections you want to select
In case you require to select longer periods, it will be required to add multiple 2-seconds. 
* To select a period go to the tab **Period>Select**
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/EEG%20PIC%201.png)

* Click on the segment or segments that you would like to process.
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/EEG%20PIC%202.png)

2. **Execute the FFT:** to Execute the FFT, go to the tab **Period>Execute FFT**
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/EEG%20PIC%203.png)

* Go to the tab **Digital Analysis** and select the diagram that you want to visualize
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/EEG%20PIC%205.png)

### Result
_The result will be different depending on the number of periods selected and the diagram selected._
Example of an EEG Digital analysis Map
![image](https://github.com/sercolbiomed/Engineering-education/blob/main/eeg%20mapping.jpg)
