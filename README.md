# Romanian bank deposits dataset

Interest rates of term deposits and savings accounts from banks in Romania, as JSON.
The dataset has the same format for individuals (persoana fizica) and companies (persoana juridica).

## Files

| File | Content |
|---|---|
| [`data/persoana-fizica.json`](data/persoana-fizica.json) | Rates for individuals |
| [`data/persoana-juridica.json`](data/persoana-juridica.json) | Rates for companies |
| [`data/deposits.json`](data/deposits.json) | Both sets in one file |
| [`last_update.json`](last_update.json) | Time of the last update, record counts, banks and file checksums |
| [`schema/deposits.schema.json`](schema/deposits.schema.json) | JSON Schema of the three data files |
| [`schema/last_update.schema.json`](schema/last_update.schema.json) | JSON Schema of `last_update.json` |

The files always contain the current data. The git history contains the earlier releases.

## Google Sheet

The same data is in a read-only [Google Sheet](https://docs.google.com/spreadsheets/d/1lDjWXxs1I3VB9hqQYSlKfF3o0isQEnlrdOkGGAAlC7s/edit?usp=sharing), with filters and a tab of the best rates.
It gets the same weekly update. To change or sort the data, select **File > Make a copy**. A copy does not update.

CSV download: [individuals](https://docs.google.com/spreadsheets/d/1lDjWXxs1I3VB9hqQYSlKfF3o0isQEnlrdOkGGAAlC7s/export?format=csv&gid=2), [companies](https://docs.google.com/spreadsheets/d/1lDjWXxs1I3VB9hqQYSlKfF3o0isQEnlrdOkGGAAlC7s/export?format=csv&gid=3),
[best rates](https://docs.google.com/spreadsheets/d/1lDjWXxs1I3VB9hqQYSlKfF3o0isQEnlrdOkGGAAlC7s/export?format=csv&gid=1).

## Use the data

Base URL: `https://raw.githubusercontent.com/wintermute-core/datasets-romania-deposits/master/`

Read `last_update.json` first. Download the data only if `last_update` changed.

```bash
BASE=https://raw.githubusercontent.com/wintermute-core/datasets-romania-deposits/master
curl -s $BASE/last_update.json | jq -r .last_update

# The five highest 12-month RON rates for individuals
curl -s $BASE/data/persoana-fizica.json | jq -r '
  [.records[] | select(.currency == "RON" and .product_type == "term" and .term == "12M")]
  | sort_by(-.rate_percent) | .[:5][] | [.rate_percent, .bank_name, .product_name, .conditions] | @tsv'
```

```python
import json
from urllib.request import urlopen

BASE = "https://raw.githubusercontent.com/wintermute-core/datasets-romania-deposits/master"
data = json.load(urlopen(f"{BASE}/data/persoana-juridica.json"))
print(data["last_update"], data["count"])
for r in data["records"]:
    if r["currency"] == "EUR" and r["term"] == "6M":
        print(r["bank_name"], r["rate_percent"], r["conditions"])
```

## Schema

### Data files

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | integer | Version of the format, now `1` |
| `last_update` | string | UTC time when the rates were read from the bank sites, ISO 8601 |
| `country` | string | `RO` |
| `customer_types` | string[] | Customer types in the file |
| `rate_basis` | string | `gross_annual_percent` |
| `count` | integer | Number of records |
| `records` | object[] | One record for each rate |

### Record

One record is one rate: one offer of one bank for one term.

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Unique in one release: `offer_id:term` |
| `offer_id` | string | Groups the terms of one offer. It can change when the bank changes the text of the offer. |
| `bank_id` | string | Stable key of the bank, for example `banca-transilvania` |
| `bank_name` | string | Name of the bank |
| `customer_type` | string | `persoana_fizica` or `persoana_juridica` |
| `product_type` | string | `term` (term deposit) or `savings` (savings account) |
| `product_name` | string | Product name from the bank, in Romanian |
| `currency` | string | ISO 4217 code, for example `RON`, `EUR`, `USD` |
| `rate_percent` | number | Gross nominal annual rate. `4.25` means 4.25% a year, before tax. |
| `term` | string | Term code, see below |
| `term_type` | string | `fixed`, `range`, `overnight`, `flexible` or `unspecified` |
| `term_value` | integer or null | Length of a fixed term, for example `12` |
| `term_unit` | string or null | `day`, `week` or `month` |
| `balance_band` | string or null | Balance tier as the bank prints it |
| `conditions` | string or null | Conditions from the bank, in Romanian |
| `valid_from` | string or null | First day of the offer, `YYYY-MM-DD` |
| `valid_until` | string or null | Last day of the offer, `YYYY-MM-DD`. This is not the maturity date. |
| `details` | object | Short English notes: `eligibility`, `channel`, `amount`, `rate_type`, `payout`, `top_ups`, `withdrawal`, `renewal`, `fees`. Each one is a string or null. |
| `source_url` | string | Bank page or document with the rate |

### Term codes

| Code | Meaning |
|---|---|
| `1M`, `3M`, `12M` | Months. One year is `12M`. |
| `30D`, `90D` | Days. `90D` is not the same as `3M`. |
| `1W` | Weeks |
| `6M-12M` | A range of terms |
| `ON` | Overnight |
| `FLEX` | No fixed term |
| `UNSPECIFIED` | The bank document does not state the term |

### last_update.json

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | integer | Version of the format |
| `last_update` | string | Same value as in the data files |
| `records` | object | Record counts: `total`, `persoana_fizica`, `persoana_juridica` |
| `banks` | string[] | Banks in this release |
| `currencies` | string[] | Currencies in this release |
| `files` | object | `records`, `bytes` and `sha256` of each data file |

## Before you compare rates

- The highest rate frequently needs new money, a salary transfer, a paid package or a minimum balance. Read `conditions`, `balance_band` and `details`.
- One bank can have more than one record for the same term, because the rate depends on the channel, the amount or the customer.
- `null` means not confirmed. It does not mean zero, free or unlimited. A `rate_percent` of `0` is a rate that the bank states.
- Compare rates only in the same currency.

## Data quality

The rates come from the public web pages and documents of the banks. Software reads them, and language models help to extract the rates and the notes.
Errors are possible. This is not an official source, an offer or financial advice. Confirm each rate at `source_url` before you use it.
