## Setup and tests

```sh
pip install -r requirements-dev.txt
pytest
python -m bob.migrate revision "describe the change"   # after editing bob/models.py
```

The tests use a synthetic plate (`bob/fixtures.py`) whose correct results are worked out by hand in its docstring. They run on SQLite; to run them on PostgreSQL as well, point `BOB_TEST_DATABASE_URL` at a throwaway database, which is emptied before every test:

```sh
BOB_TEST_DATABASE_URL=postgresql+psycopg://bob:password@127.0.0.1:5433/bobtest pytest
```

## Standards checks

`tests/test_standards.py` checks the exports against their standards: ISA-JSON against the official schemas (committed in `tests/standards/isa-json/`), SBOL 2.3 against the SBOL validator at validator.sbolstandard.org, which receives only the synthetic test document, and the RO-Crate against the RO-Crate 1.2 and ISA RO-Crate profiles with `roc-validator`, which fetches the RO-Crate context once. The network tests are skipped when the service cannot be reached.

## SynBioHub tests

`tests/test_synbiohub.py` runs against a real SynBioHub when `BOB_TEST_SYNBIOHUB` points at one; `tests/synbiohub/` holds a throwaway instance (SynBioHub 1.6.1 with Virtuoso) and the script that sets up its test account:

```sh
docker compose -p sbhqa -f tests/synbiohub/docker-compose.yml up -d
python tests/synbiohub/setup.py
BOB_TEST_SYNBIOHUB=http://127.0.0.1:7777 pytest tests/test_synbiohub.py
```
