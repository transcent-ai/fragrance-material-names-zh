# Fragrance ingredient names in English and Chinese, with CAS numbers

香料中英名稱對照表（繁體、簡體、CAS 號）· 香料中英文名称对照表（香精香料、精油、单体，含 CAS 号）

780 fragrance materials with their English, Traditional Chinese and Simplified Chinese names and CAS numbers.

Traditional and Simplified names are written separately, because the trade uses different words, not only different
characters:

| English | 繁體 | 简体 | CAS |
| --- | --- | --- | --- |
| Clary sage essential oil | 快樂鼠尾草油 | 香紫苏油 | 8016-63-5 |
| Labdanum absolute | 勞丹脂原精 | 赖百当净油 | 8016-26-0 |
| Vanillin | 香草醛 | 香兰素 | 121-33-5 |
| Vetiver essential oil | 岩蘭草油 | 香根油 | 8016-96-4 |

## Files

[`data/names.csv`](data/names.csv) and [`data/names.json`](data/names.json) hold the same rows.

| Column | Meaning |
| --- | --- |
| `name` | English name used in the trade, which may be a trade name |
| `zh_hant` | Traditional Chinese |
| `zh_hans` | Simplified Chinese |
| `cas` | CAS number |
| `kind` | aroma chemical, essential oil, absolute or extract |
| `url` | The material's page on transcent.ai |

## Before you use it

- CAS numbers are not unique here. Materials from the same plant often share one: Labdanum absolute and Cistus essential
  oil are both 8016-26-0. Do not use the CAS number as a key.
- Chinese names vary between regions and suppliers. Each row gives one name in common use, or the chemical name where the
  material has no settled Chinese name. For labels and safety documents, use the name the regulation asks for.
- Every CAS number passes its check digit. The CAS numbers of all but 15 aroma chemicals were also found on
  [PubChem](https://pubchem.ncbi.nlm.nih.gov/) in December 2026.

Found a wrong or better name? Open an issue with the CAS number and where the name is used.

## Related

- [EU fragrance allergens](https://github.com/transcent-ai/eu-fragrance-allergens-2023-1545): the 81 Annex III entries as JSON and CSV
- [IFRA categories and fragrance maths](https://github.com/transcent-ai/ifra-51st-categories-and-math): dilution, dosage and IFRA 51st product categories
- [gcms-peak-table](https://github.com/transcent-ai/gcms-peak-table): read GC-MS peak tables into one format

## License

[CC BY 4.0](LICENSE). Credit "Transcent" with a link to https://transcent.ai. Trade names belong to their owners and are
used only to identify the materials.
