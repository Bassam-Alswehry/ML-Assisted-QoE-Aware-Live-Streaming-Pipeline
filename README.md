# ML-Assisted QoE-Aware Live Streaming Pipeline

## Overview
This project simulates a modern live streaming pipeline where machine learning assists the streaming infrastructure in detecting high-value moments during live broadcasts.

The system combines **ML highlight detection** with **streaming QoE metrics** (latency, cache efficiency, delivery health) to support highlight promotion while maintaining viewer experience.

## Pipeline

ML Event Detection  
↓  
Encoding Pipeline (ABR ladder: 240p / 480p / 720p)  
↓  
CDN Delivery Simulation  
↓  
QoE Monitoring  
↓  
Hybrid Decision Layer

Final decision metric:

`final_ops_score = priority_score_hybrid × delivery_health`

## Streaming Architecture (Reference)

OBS / Camera Feed  
↓  
AWS MediaLive  
↓  
AWS MediaPackage  
↓  
CloudFront CDN  
↓  
HLS Player

## Tech Stack

Python  
Pandas / NumPy  
FFmpeg  
CDN Simulation  
QoE Metrics  
AWS Elemental Architecture

## Author

Bassam Al-Swehry  
ML Engineer — Video & Streaming Systems
