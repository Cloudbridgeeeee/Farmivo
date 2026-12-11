# Farmivo — proposed AWS architecture

Farmivo is designed on AWS so satellite imagery, weather data and field records are processed at scale, and each buyer's grower network stays private.

## Request flow

1. Field registry
2. Satellite + weather
3. AWS Batch
4. Amazon S3
5. SageMaker AI
6. DynamoDB
7. Buyer review
8. Bedrock briefing

## Services

### Amazon SageMaker AI

**Role:** Train and host supply forecasts

Trains volume and timing models on field registrations, satellite indices, weather and past collections, evaluating accuracy against previous seasons.

### Amazon S3

**Role:** Store imagery and field data

Holds processed satellite tiles, field boundaries and registrations encrypted at rest, with lifecycle rules for older imagery.

### AWS Batch

**Role:** Process satellite imagery

Runs imagery processing jobs that compute crop condition indices for every registered field as new observations arrive.

### AWS Lambda

**Role:** Refresh forecasts and plans

Triggers forecast refreshes when new imagery or weather arrives and rebuilds collection schedules.

### Amazon DynamoDB

**Role:** Keep fields, forecasts and plans

Stores growers, fields, forecasts, approved schedules and audit events for fast reads in the field app and workspace.

### Amazon Bedrock

**Role:** Draft supply briefings

Drafts weekly supply briefings and answers questions about the season, grounded in approved forecasts and edited by a person.

## Principles

- **Grower data protected** — Farmer details stay with the buyer who registered them.
- **Uncertainty shown** — Cloud cover and missing data widen the forecast range visibly.
- **Season-scale compute** — Imagery processing scales up at peak and down off-season.

## Safeguards

- **Buyers decide** — Farmivo recommends schedules. Procurement teams approve every plan.
- **Ranges, not promises** — Every forecast has a confidence range, and low-confidence areas are marked.
- **Not a farmer score** — Forecasts are used for planning, never to rate, price or exclude individual farmers.
- **Private grower data** — Grower and field data are encrypted and never shared across buyers.

## MVP scope

We start with your main crop in one sourcing region. Your agents register fields, Farmivo forecasts supply through the season, and we compare forecasts with actual collections at harvest.

- Field and grower registration
- Satellite crop condition by field
- Weekly supply forecasts by area
- Collection schedule recommendations
- End-of-season accuracy report
