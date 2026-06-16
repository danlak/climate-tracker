# Overshoot — Tracking the Path to 2°C

A single-page interactive site tracking the global surface temperature anomaly against the 1850–1900 pre-industrial baseline, with a statistical trend-extrapolation model projecting when the 1.5°C and 2°C Paris Agreement thresholds will be permanently crossed.

## Features

- Historical annual anomaly data from NASA GISTEMP v4, converted to the 1850–1900 pre-industrial baseline (+0.19°C offset)
- Three projection models: 10-year linear trend, 20-year linear trend, and accelerating (quadratic) warming
- Adjustable projection horizon (2030–2100)
- Threshold crossing year displayed for both 1.5°C and 2°C

## Stack

Static HTML/CSS/JS — no build step, no framework, no dependencies. Deploy anywhere that serves a file.

## Data sources

- [NASA GISTEMP v4](https://data.giss.nasa.gov/gistemp/)
- [Copernicus Climate Pulse](https://pulse.climate.copernicus.eu/)
- Paris Agreement threshold language: UNFCCC (2015)
