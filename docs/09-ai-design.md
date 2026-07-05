# 09 - AI Design

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the Artificial Intelligence architecture used by the Textile Commerce Automation Platform (TCAP).

The AI Module assists merchants by extracting structured business information from unstructured images and conversations.

The AI module provides recommendations.

It never performs business decisions.

---

# AI Objectives

The AI system shall:

- Understand textile images
- Extract product metadata
- Extract prices
- Identify fabrics
- Identify colours
- Generate product descriptions
- Classify products
- Improve search
- Understand customer intent
- Support future recommendation engines

---

# AI Principles

The platform follows these principles.

1. AI assists business processes.

2. AI never approves orders.

3. AI outputs confidence scores.

4. Merchant always has final control.

5. AI providers are replaceable.

6. AI failures must not stop business workflows.

---

# AI Architecture

# AI Processing Architecture

```mermaid
flowchart LR

subgraph Input
    image[Product Image]
end

subgraph AI Module
    vision[Vision Service]
    metadata[Metadata Extraction]
    prompt[Prompt Manager]
    adapter[AI Provider Adapter]
end

subgraph Providers
    openai[OpenAI]
    gemini[Gemini]
    claude[Claude]
    ollama[Ollama]
end

subgraph Output
    product[Product Module]
end

image --> vision
vision --> metadata
metadata --> prompt
prompt --> adapter

adapter --> openai
adapter --> gemini
adapter --> claude
adapter --> ollama

openai --> product
gemini --> product
claude --> product
ollama --> product
```

---

# AI Components

The AI Module consists of:

Vision Service

Metadata Service

Prompt Manager

Provider Adapter

Embedding Service

Recommendation Engine (Future)

Intent Detection

Search Assistant

---

# Vision Service

Purpose

Analyze product images.

Responsibilities

Detect textile products.

Identify colours.

Identify patterns.

Identify borders.

Detect fabric.

Identify category.

Estimate confidence.

Produces

VisionResult

Consumes

Product Image

---

# Metadata Service

Purpose

Convert AI output into structured business metadata.

Example

Input

Blue Silk Saree with Temple Border

Output

```
Category : Saree

Fabric : Silk

Colour : Blue

Border : Temple

Occasion : Wedding
```

Produces

Product Metadata

---

# Prompt Manager

Purpose

Maintain AI prompts.

Responsibilities

Version prompts.

Prompt templates.

Prompt optimization.

Prompt testing.

Prompt reuse.

Business modules never contain prompts.

---

# AI Provider Adapter

Purpose

Abstract external AI providers.

Supported Providers

OpenAI

Google Gemini

Claude

Azure OpenAI

Ollama

Future providers

Business modules never depend on a specific AI provider.

---

# AI Provider Interface

Every provider implements

```
analyzeImage()

extractMetadata()

generateDescription()

generateEmbeddings()

detectIntent()
```

---

# Vision Analysis

Input

Product Image

Output

Structured Metadata

Example

```
Category

Saree

Colour

Blue

Fabric

Soft Silk

Pattern

Temple Border

Sleeve

N/A

Confidence

97%
```

---

# OCR Integration

AI does not perform OCR.

OCR executes independently.

AI receives OCR results.

Example

OCR

↓

Price = ₹1850

↓

AI

↓

Associates price with product

---

# Product Classification

The AI identifies product categories.

Supported Categories

Saree

Churidhar

Kurti

Dress Material

Blouse Piece

Lehenga

Dupatta

Shawl

Night Dress

Kids Wear

Future categories can be added without code changes.

---

# Fabric Detection

Examples

Cotton

Silk

Soft Silk

Banarasi Silk

Linen

Georgette

Chiffon

Organza

Khadi

Rayon

Viscose

Polyester

Unknown

Confidence score included.

---

# Colour Detection

Supported

Blue

Green

Red

Pink

Yellow

Purple

Orange

Black

White

Cream

Grey

Multi Colour

AI may return multiple colours.

---

# Pattern Detection

Examples

Printed

Floral

Temple Border

Checks

Plain

Striped

Designer

Embroidery

Jacquard

Digital Print

Zari

Handloom

---

# Product Description Generation

AI generates descriptions.

Example

```
Beautiful Blue Soft Silk Saree

Golden Temple Border

Ideal for Wedding and Festival Wear

Premium Finish
```

Merchant can edit before publishing.

---

# AI Metadata Model

Every product receives

Category

Fabric

Colour

Pattern

Border

Occasion

Brand

Collection

Tags

Description

Confidence Score

Embedding Reference

---

# Customer Intent Detection

Future capability.

Examples

```
Need 2

↓

Place Order
```

```
Available?

↓

Availability Inquiry
```

```
Price?

↓

Price Inquiry
```

```
Send More Pics

↓

Product Inquiry
```

Intent detection assists Order Module.

---

# Embedding Service

Purpose

Generate vector embeddings.

Supports

Semantic Search

Recommendation

Image Similarity

Duplicate Detection

Future AI features.

---

# AI Search

Supports

Keyword Search

Semantic Search

Image Similarity

Metadata Search

Colour Search

Fabric Search

Pattern Search

---

# Confidence Score

Every AI response includes confidence.

Example

```
Fabric

Silk

Confidence

98%
```

Business rules

Confidence >95%

Accept automatically.

Confidence 70-95%

Mark as suggested.

Confidence <70%

Merchant review required.

---

# AI Failure Handling

If AI fails

Product creation continues.

Merchant receives notification.

Metadata remains empty.

AI can retry later.

Business should never stop.

---

# AI Processing Flow

```mermaid
sequenceDiagram

Merchant->>Product Module: Upload Image

Product Module->>OCR Module: Extract Text

OCR Module-->>Product Module: Price

Product Module->>Vision Service: Analyze Image

Vision Service->>AI Provider: Vision Prompt

AI Provider-->>Vision Service: Metadata

Vision Service-->>Product Module: Structured Result

Product Module->>Database: Save Product
```

---

# Prompt Strategy

Prompts are stored separately.

Advantages

Easy updates.

Prompt versioning.

Provider independence.

Testing.

Localization.

Business modules never contain prompt text.

---

# Performance Requirements

Image Analysis

< 5 seconds

Metadata Extraction

< 3 seconds

Description Generation

< 2 seconds

Overall AI Pipeline

< 8 seconds

---

# Security

AI requests must

Remove sensitive data.

Avoid customer information.

Log prompt versions.

Track request IDs.

Encrypt API keys.

---

# Future AI Capabilities

Recommendation Engine

Automatic Tagging

Duplicate Product Detection

Image Similarity Search

Auto Inventory Suggestions

Demand Forecasting

Customer Purchase Prediction

Sales Analytics

AI Chat Assistant

Voice Ordering

Multi-language Product Descriptions

---

# Risks

Possible challenges

Hallucinated metadata

Incorrect fabric identification

Poor image quality

Provider downtime

API rate limits

Large images

Prompt drift

Mitigation

Confidence scores

Merchant approval

Provider abstraction

Retry strategy

Monitoring

---

# AI Design Principles

The AI Module must

Be stateless.

Be provider-independent.

Produce structured output.

Return confidence.

Avoid business decisions.

Be easily replaceable.

Fail gracefully.

---

# Summary

The AI Module enhances the Textile Commerce Automation Platform by transforming unstructured product images into structured business information.

The module is intentionally isolated behind an AI Provider Adapter, ensuring that business modules remain independent of AI vendors while enabling future expansion into semantic search, recommendations, and intelligent commerce automation.