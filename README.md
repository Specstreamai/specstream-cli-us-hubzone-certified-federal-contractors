# US HUBZone Certified Federal Contractors CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Federal Government Contractor v2 Directory** (233,286 total rows across US federal government contract award and prime vendor lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US HUBZone Certified Federal Contractors"
```

## Sample Schema

Columns: `contractor`, `uei`, `agency_label`, `subagency_label`, `naics_code`, `naics_label`, `city`, `state_name`, `setaside_label`, `size_label`, `value_display`, `expiration_date`, `award_id`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-gov-contractor-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
