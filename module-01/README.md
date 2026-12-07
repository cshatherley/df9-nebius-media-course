# Module 1: Consistent Media Generation on GPUs

**Course:** Production AI Agents for Generative Media
**Providers:** DataTalksClub and Nebius
**Completed:** 7 December 2026
**Author:** Chris Hatherley, Datum Foundry Nine

## Creative Idea

Vinny is a robot mascot for my AI development company,
Datum Foundry Nine. I chose him for this project to
explore different visual interpretations of his character
and develop a more distinctive personality through
generative AI imagery.

## Infrastructure

- Provider: Google Cloud
- Region: us-central1-b (Iowa)
- Instance: g2-standard-8 (Spot)
- GPU: NVIDIA L4 (24 GB VRAM)
- CPU: 8 vCPUs
- RAM: 32 GB
- Storage: 100 GB
- Execution: JupyterLab with direct GPU inference
- PyTorch: 2.13.0

I adapted the course's DevLab notebook to run on Google
Cloud rather than Nebius infrastructure.

## Model and Generation Settings

- Model: Efficient-Large-Model/Sana_1600M_1024px_diffusers
- Modality: Image
- Resolution: 512 x 512
- Assets generated: 10
- Seeds: 100-109
- Model loaded once and reused across all generations

### Prompt

A charming retro-futuristic robot named Vinny, with a
brushed metal body, expressive illuminated eyes and teal
accents, working inside a cosy AI research laboratory,
detailed digital illustration, warm cinematic lighting.

## Benchmark Results

| Measurement | Result |
|---|---:|
| Infrastructure startup (estimated from logs) | 18.64s |
| Model loading | 66.53s |
| Fixed overhead | 85.17s |
| Median generation time | 4.90s |
| Total generation time (10 images) | 49.06s |
| Estimated hourly Spot rate | $0.5108 |

## Projected Cost at 1,000 Assets

1. Fixed overhead: 18.64 + 66.53 = 85.17 seconds
2. Generation time: 4.90 x 1000 = 4900 seconds
3. Total time: 4900 + 85.17 = 4985.17 seconds
4. Convert to hours: 4985.17 / 3600 = 1.38477 hours
5. Total cost: 1.38477 x 0.5108 = $0.70734
6. Cost per asset: 0.70734 / 1000 = $0.00070734

**Projected cost per asset: $0.00070734 USD**

This is a compute-only projection using the median
generation time. It excludes storage, networking,
initial environment installation and idle time.

The startup duration is estimated from Google Cloud
boot logs. The hourly price is a published Spot rate
estimate rather than a verified final billing charge.

## Generated Assets

The ten images and individual generation timings
are included alongside this README.

## What I Learned

- Running JupyterLab remotely through an SSH tunnel.
- Installing a GPU-enabled Python environment.
- Loading a model directly into GPU memory.
- Verifying reproducibility using SHA-256 hashes.
- The practical impact of Spot GPU preemption.
- Measuring model loading and generation latency.
- Amortising fixed costs across larger batches.

The homework batch reused the model loaded during the
earlier notebook exercises.

All generated homework assets were downloaded and the
GPU instance was stopped after the practical session.

## Learning in Public

- https://x.com/DatumFoundryAI/status/2129971330548117791
- https://x.com/DatumFoundryAI/status/2129971460106052005
