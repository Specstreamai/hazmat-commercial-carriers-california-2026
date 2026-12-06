# Hazmat Commercial Trucking Carriers in California (2026 Sample)

Zero dependency MIT Python CLI and 50 row zero PII open sample extracted from the live SpecStream dataset (6,660 verified records as of December 2026). Every row includes a verifiable public source URL with zero personal emails or phone numbers.

Download the full 6,660 row CSV and Excel dataset on SpecStream:

* Full verified dataset: [https://specstream.ai/data/commercial-fleet-lists/hazmat-carriers-in-california](https://specstream.ai/data/commercial-fleet-lists/hazmat-carriers-in-california)
* Ready CSV dataset catalog: [https://specstream.ai/data/lists](https://specstream.ai/data/lists)
* Live API and MCP documentation: [https://specstream.ai/docs/api](https://specstream.ai/docs/api)

## Usage

```bash
git clone https://github.com/Specstreamai/hazmat-commercial-carriers-california-2026.git
cd hazmat-commercial-carriers-california-2026
python3 cli.py --limit 10
python3 cli.py --search "a" --json
python3 cli.py --live
```

## Schema

| Column | Description |
|---|---|
| `Legal Name` | Verified field from the live SpecStream commercial fleet lists dataset |
| `DBA Name` | Verified field from the live SpecStream commercial fleet lists dataset |
| `USDOT` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Power Units` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Drivers` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Cargo Carried` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Hazmat` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Operation` | Verified field from the live SpecStream commercial fleet lists dataset |
| `City` | Verified field from the live SpecStream commercial fleet lists dataset |
| `State` | Verified field from the live SpecStream commercial fleet lists dataset |
| `ZIP Code` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Last Update` | Verified field from the live SpecStream commercial fleet lists dataset |
| `Source` | Verified field from the live SpecStream commercial fleet lists dataset |

## Coverage

* Sample rows included: 50
* Total verified rows in full dataset: 6,660
* Sample license: MIT (code) and CC BY 4.0 (sample data, attribution to SpecStream at https://specstream.ai/data/commercial-fleet-lists/hazmat-carriers-in-california)
