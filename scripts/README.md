# Building dataset

Requirements:

- Python3

To build the dataset, download the [JSON file of HS 2022 codes](https://comtradeapi.un.org/files/v1/app/reference/H6.json) from UN Comtrade. Then execute the conversion script as follows.

```bash
`scripts/convert.py -i <input filename> -o <output filename>`

# for example:
# scripts/convert.py -i classificationH6.json -o hs2022.csv
```
