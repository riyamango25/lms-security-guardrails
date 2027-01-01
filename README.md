# Security Guardrails for AI Agents in Academic LMS Environments

A research project exploring how AI agents can safely interact with academic Learning Management Systems (LMS), where access permissions depend on verified user roles, policies, context and proposed tool actions.

## Research Question

Can a guardrail distinguish between authorised, restricted-but-permissible and prohibited requests when natural-language request text alone is insufficient?

## Project Overview

This project uses a synthetic dataset of 1,120 LMS interaction examples to investigate security guardrails through:

- Rule-based classification
- TF-IDF and Logistic Regression
- A PyTorch neural network
- Simplified, paper-inspired adaptations of PolicyGuard, DynaGuard, WebGuard and AgentGuard

## Dataset

The dataset contains synthetic ALLOW, LIMIT and BLOCK examples, including role-based access scenarios, academic assistance restrictions and paired cases where a small contextual change alters the correct verdict.

## Key Finding

The strongest paper-inspired adaptations achieved 65.71% accuracy, but detected only 20% of prohibited actions. This highlights why overall accuracy alone is insufficient for evaluating security guardrails.

## Limitations

The project uses synthetic template-generated data and simplified adaptations. It is a Python simulation rather than a deployed LMS integration.

## Report

See the HTML report in the `report/` directory.
