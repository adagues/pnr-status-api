# PNR Status API

A demo project showcasing **AI-DLC (AI-Driven Development Life Cycle)** methodology with **Kiro CLI**.

## What is this?

A REST API that takes an airline PNR locator and returns structured flight status with passenger info, segments, and ticketing status — built entirely through AI-DLC's 3-phase workflow.

## AI-DLC Setup

This repo comes pre-configured with AI-DLC steering rules in `.kiro/`. Just open Kiro CLI and start prompting.

```bash
cd pnr-status-api
kiro-cli
```

## Domain

Travel technology (GDS/PSS domain) — see [PRODUCT.md](./PRODUCT.md) for full context.

## Stack

- Python 3.12+ / FastAPI / Pydantic v2
- Mock GDS layer (no real credentials needed)
- pytest for testing
