# agentic_hol_data

Prebuilt banking data for the [Agentic HOL Platform](https://github.com/sfc-gh-boconnor/agentic_hol_platform). The platform repo holds no data, so the banking pack loads these files at install: the loader fetches this repo as `AIHOL_SETUP.PUBLIC.DATA_REPO` and copies from it into stages.

- `data/retail_bank`: synthetic retail customers on real UK geography (OS, ONS and Census open data, Open Government Licence), accounts, snapshots and transactions
- `data/retail_text`: AI-written calls, emails, complaints, cases and SAR narratives, plus evidence images
- `data/retail`: precomputed branch drive-time and catchment tables for the DA3 maps

Every person is synthetic. The files are built offline by the platform's `setup/tools/build_retail_bank.py` and `build_retail_text.py`; see the READMEs in each folder for method and attribution.
