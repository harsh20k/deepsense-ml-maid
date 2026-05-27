# Deepsense ML Maid

**ModelForge** is an agentic system that takes a project brief from an ML engineer and generates a ready-to-train base model architecture — PyTorch code plus a YAML training config — so engineers can skip the scaffolding step and go straight to fine-tuning and experimentation.

## Overview

The pipeline runs through five agents orchestrated by LangGraph:

1. **Requirement extraction** — multi-turn dialogue with the engineer to parse task type, modality, domain, and constraints
2. **Dataset analysis** — automated profiling of image resolution, class distribution, and domain characteristics
3. **Architecture selection** — multi-turn dialogue to choose between CNN, ViT, or hybrid; selects backbone and head
4. **Model generation** — outputs a PyTorch model file and YAML training config
5. **Validation** — sanity checks param count, FLOPs, overfitting risk, and tensor shape compatibility

Two human-in-the-loop decision gates guard the flow: a context sufficiency check before generation and a pass/fail validation review before delivery.

## Auditability

Every agent turn, gate decision, and final output is written to DynamoDB with `session_id`, `agent_name`, `turn_number`, `message`, `timestamp`, and `state_hash` — enabling full replay of any model's generation history.

## Stack

| Layer | Tool |
|---|---|
| Orchestration | LangGraph (multi-agent supervisor) |
| LLM | AWS Bedrock (Claude) |
| Dataset profiling | AWS Lambda |
| Audit log | DynamoDB |
| Model output | S3 |
| Entry point | API Gateway → Lambda |

No EC2 needed. Fully serverless.

## Context

Proposed by Prof. Lu Yang (DeepSense / Dalhousie University) as a way to reduce project ramp-up time for ML engineers working across diverse image domains.
