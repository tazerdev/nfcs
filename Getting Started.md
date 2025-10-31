# Getting Started with NFCs: Setting up BirdNET-Analyzer and Nighthawk

## Prerequisites

### Operating System

This tutorial is focused on a Windows 10/11 environment. A Linux centric tutorial may be added at a later date, but the steps for creating the virtual environments and running the analyzers are nearly identical.

### Python

You will need a recent version of Python (the developers of BirdNET recommend Python 3.10 or 3.11.) You can download an install from the [official Python download page](https://www.python.org/downloads/). Both BirdNET and Nighthawk may not work under newer Python environments, as they rely on 3rd party modules which may not have been ported yet.

### Git

You will also need Git in order to clone the BirdNET-Analyzer repository. You can download a classic installer from the [official Git download page](https://git-scm.com/install/windows). Or you can use winget if you don't already have Git installed:

```shell
winget install --id Git.Git -e --source winget
```

## Initial Setup

In this tutorial we'll be creating and working within a temporary directory:

```shell
mkdir temp && cd temp
```

## BirdNET-Analyzer

Clone the BirdNET-Analyzer repository:

```shell
git clone https://github.com/birdnet-team/BirdNET-Analyzer.git
```

Create a python virtual environment:

```shell
python -m venv birdnet-venv
```

And then activate it:

```shell
.\birdnet-venv\Scripts\activate
```

Install the necessary dependencies into the new venv:

```shell
pip install numpy librosa keras tqdm tensorflow
```

## Analyzing a File

Set the PYTHONPATH environment variable (this tells python to check that directory for dependencies when you run BirdNET):

```shell
$env:PYTHONPATH=".\BirdNET-Analyzer"
```

You can now analyze the file (Note that BirdNET will download some Model related files the first time you run it) (55s):

```shell
.\birdnet-venv\Scripts\python.exe -m birdnet_analyzer.analyze --lon -78.639 --lat 35.780 -o ./ .\RPI1_20250602_010000-0400.WAV
```

## Working With the Results

Load the results file into a PowerShell object:

```shell
$data = Import-Csv -Delimiter "`t" -Path ".\RPI1_20250602_010000-0400.BirdNET.selection.table.txt"
```

Display all results, but only specific columns:

```shell
$data | select "Begin Time (s)","End Time (s)","Confidence","Common Name"
```

Display all results sorted by Common Name:

```shell
$data | select "Begin Time (s)","End Time (s)","Confidence","Common Name" | sort "Common Name"
```

Display only results where the Common Name contains "Gallinule"

```shell
$data | select "Begin Time (s)","End Time (s)","Confidence","Common Name" | ? "Common Name" -like *Gallinule*
```

Display only the results where the confidence level is above 0.85:

```shell
$data | select "Begin Time (s)","End Time (s)","Confidence","Common Name" | Where-Object { [float]$_.Confidence -ge 0.85 }
```

Generate Audacity labels:

```shell
(
  Import-CSV -Delimiter "`t" ".\RPI1_20250602_010000-0400.BirdNET.selection.table.txt" |
  select "Begin Time (s)","End Time (s)","Common Name" |
  ConvertTo-csv -Delimiter "`t" -NoTypeInformation |
  Select-Object -Skip 1
) -replace '"' | Add-Content "RPI1_20250602_010000-0400_audacity.txt"
```

## Audacity

Launch Audacity and load the audio file:

```shell
& 'C:\Program Files\Audacity\Audacity.exe' RPI1_20250602_010000-0400.WAV
```

## Nighthawk

If you still within the birdnet virtual environment, deactivate it before proceeding:

```shell
deactivate
```

Next, create a python virtual environment:

```shell
python -m venv nighthawk-venv
```

And then activate it:

```shell
.\nighthawk-venv\Scripts\activate
```

Install the Nighthawk into the new venv:

```shell
pip install nighthawk
```

### Analyzing a File

You're now ready to analyze a file (when the nighthawk-venv is active you will have a nighthawk.exe binary in your path):

```shell
.\nighthawk-venv\Scripts\nighthawk.exe .\RPI1_20250602_010000-0400.WAV
```

### Working With the Results

Load the results file into a PowerShell object:

```shell
$data = Import-Csv -Path ".\RPI1_20250602_010000-0400_detections.csv"
```

Generate Audacity labels and append to the existing labels file:

```shell
(
  Import-CSV ".\RPI1_20250602_010000-0400_detections.csv" |
  select "start_sec","end_sec","predicted_category" |
  ConvertTo-csv -Delimiter "`t" -NoTypeInformation |
  Select-Object -Skip 1
) -replace '"' | Add-Content "RPI1_20250602_010000-0400_audacity.txt"
```
