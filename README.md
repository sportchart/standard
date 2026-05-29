# TopChart - Open Sports Data Standard

[![License: CC0](https://img.shields.io/badge/License-CC0-green.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

Open standard for sports data that lets federations publish results in a unified format while keeping 100% control of their systems.

**Not a proprietary platform.** Just infrastructure.

---

## The Problem

Sports data is fragmented across Europe:

- CYSAF publishes PDFs (sailing)
- CMF publishes Excel (motorsports)
- Football federations publish via custom APIs
- Small clubs: HTML or nothing
- **No federation wants to replace their existing system**
- Data silos prevent aggregation and network effects

## The Solution

Federation keeps their system + publishes to open standard = data becomes interoperable.

```
Your system          Open Standard       TopChart (optional)
    ↓                     ↓                      ↓
Keep control     +  publish results  +  beautiful UI
```

## Core Model

### Event-Centric Data

**Event Metadata:**
```json
{
  "event_id": "uuid",
  "event_name": "CYSAF Championship 2025",
  "event_date": "2025-06-14",
  "location": "Larnaca",
  "sport": "sailing",
  "federation": "CYSAF"
}
```

**Results (flat table):**
```json
[
  {
    "event_id": "...",
    "athlete_name": "Petros G.",
    "club": "Marina",
    "class": "ORC-A",
    "position": 1,
    "points": 9
  }
]
```

Simple. Universal. Interoperable.

---

## How to Use

### For Federations

1. Publish your results in this format
2. Share via API, JSON, CSV, or webhook
3. Optional: Use TopChart premium features for beautiful UI

**Zero switching costs. Zero vendor lock-in.**

### For Developers

```python
# Python
from sportchart import publish_results
federation.publish(event_data, results)

# JavaScript
import { TopChartPublisher } from '@sportchart/sdk';
await publisher.publish(event, results);

# Go
import "github.com/sportchart/publish"
publisher.PublishEvent(event, results)
```

---

## Key Features

✅ **Open (CC0)** - Use freely, forever
✅ **Federation-Friendly** - Keep your system, just publish
✅ **Interoperable** - Works with any aggregator
✅ **Simple** - Event + flat results = entire model
✅ **Network Effects** - More data = exponentially more valuable

---

## Architecture

**Layer 1: Open Standard** (this repo)
- JSON Schema specification
- REST API specification
- Data model definition
- Publishing guidelines

**Layer 2: Reference Implementations**
- Python library
- JavaScript SDK
- Go package

**Layer 3: Optional Aggregator** (TopChart)
- Beautiful UI for results
- Cross-federation analytics
- Premium features

**Standard works WITHOUT Layer 3.**

---

## Licensing

| Component | License | Why |
|---|---|---|
| Standard spec | CC0 | Everyone uses freely |
| Reference code | MIT | Fork and improve |
| Implementations | MIT | No strings attached |
| Data | CC0 | Public domain |
| Docs | CC-BY-4.0 | Attribution only |

---

## For Federations Adopting This

### Getting Started

1. Read the specification (in `/spec/`)
2. Choose implementation (Python/JS/Go)
3. Publish your first event
4. Optional: Use TopChart for premium UI

### Benefits

✅ Official results (ground truth from spotters if needed)
✅ Beautiful display (optional TopChart premium)
✅ Cross-federation visibility
✅ Athlete tracking across competitions
✅ Analytics and insights

---

## Examples

See `/examples/` for:
- Sample event data
- API request/response
- Federation setup guide
- Integration patterns

---

## Contributing

This is an open standard. Improvements welcome!

Submit issues or pull requests for:
- Schema improvements
- New fields
- Use cases
- Implementation bugs

---

## Contact

**Project Lead:** Aleksandr Fediaev
linkedin.com/in/artiman

---

**Open sports data infrastructure for everyone.** 🚀

Made with ❤️ for European sports federations.
