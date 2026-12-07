# AI-Powered Electrical Safety Inspection

## Overview

An end-to-end Computer Vision and OCR system designed to support pre-task safety inspections in electrical infrastructure and power distribution projects.

The project bridges electrical infrastructure project management with artificial intelligence and digital transformation.

## Key Features

- Automated PPE violation detection.
- Multi-worker PPE association.
- Worker authorization and contractor card verification using OCR.
- Mobile-friendly inspection interface.
- Asynchronous AI inference and failure recovery.
- Authentication and access control.
- Model versioning and ONNX optimization.
- System monitoring and encrypted backups.
- ![System Architecture](ppe-architecture.svg)

## Technology Stack

**Computer Vision:** Python, YOLO11, PyTorch, ResNet-18, ONNX Runtime.

**OCR:** PaddleOCR.

**Backend:** FastAPI, PostgreSQL, Redis, Celery.

**Infrastructure:** Docker, NGINX, HTTPS.

**Observability:** Prometheus, Grafana, Loki, Tempo.

## Local Validation Results

| Metric | Result |
|---|---:|
| YOLO validation mAP50 | 88.02% |
| YOLO validation mAP50-95 | 63.87% |
| Completed test inspections | 300/300 |
| Completed analysis jobs | 900/900 |
| Concurrent test workflows | 50 |
| Mean workflow latency | 58.94 seconds |
| P95 workflow latency | 73.73 seconds |
| Controlled PPE violation recall | 94.12% |
| Controlled PPE violation precision | 55.17% |

Load testing used an isolated environment and repeated test images. PPE violation metrics were measured on 21 edited evaluation images and do not establish independent field accuracy.

A physical mobile test successfully detected missing helmet and safety footwear in an unedited worker image.

## Business Applications

- Electrical infrastructure projects.
- Power distribution networks.
- Contractor safety inspections.
- Industrial safety management.
- AI-enabled digital transformation.

## Project Status

Locally validated engineering prototype. Further field evaluation, model improvements, security review and deployment-specific testing are required before production use.

The full-workflow 60-second performance target remains unmet. AI-generated results require human review.

## Privacy

This repository is a public engineering case study. Private datasets, worker photographs, identity documents, model weights, credentials and application source code are not distributed.

## Project Demo

Watch the narrated demonstration of the AI-powered electrical safety inspection system.



https://github.com/user-attachments/assets/bee54d5b-301e-4b02-b305-26d7772fd857


