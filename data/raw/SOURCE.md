# Raw data source

- Dataset: NYC 311 service requests, a 111,069-row extract (requests created 4-31 October 2013)
- Original publisher: NYC Open Data (https://opendata.cityofnewyork.us/)
- Copy used: https://github.com/jvns/pandas-cookbook, `cookbook/data/311-service-requests.csv`, commit 69d3389e4d9fee6dcf8e59e4c91397e81da79163
- That repository is licensed CC BY-SA 4.0. Keep this attribution if you redistribute the data.
- Stored here gzip-compressed to stay under GitHub's large-file warning. The decompressed bytes are unchanged.
- SHA-256 of the decompressed CSV: `910a32c684435a8cc4d75e55abe2c6b8a1ba4af0724b06d3ca4dc9c76ce8a1a3` (checked by `clean.py` on every run)

Never edit this file. All changes belong in `clean.py`.
