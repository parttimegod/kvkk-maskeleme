# kvkk-maskeleme

[![test](https://github.com/parttimegod/kvkk-maskeleme/actions/workflows/test.yml/badge.svg)](https://github.com/parttimegod/kvkk-maskeleme/actions/workflows/test.yml) [![python](https://img.shields.io/badge/python-3.11%2B-blue)](https://www.python.org/) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

I work as a court clerk. Turkish documents carry a lot of identifiers: TC identity numbers, tax numbers, IBANs, phone numbers. Before a document like that can be shared, they have to come out.

A pattern alone is not enough, because most numbers of the right length are not identifiers. kvkk-maskeleme verifies the check digits where a format has them, replaces each value with a placeholder, and scans its own output for anything left behind. Names and addresses cannot be found by pattern, so the library can also call an optional local model for those.

The CLI uses patterns only and has no model option, so it leaves names and free-text addresses unchanged:

```text
Input:  Deniz Çelik, telefon: 0532 000 00 00; e-posta: kisi@example.test
Output: Deniz Çelik, telefon: <TELEFON_1>; e-posta: <EPOSTA_1>
```

## Run

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/). The core library and CLI use only the standard library.

```bash
echo "Deniz Çelik, telefon: 0532 000 00 00; e-posta: kisi@example.test" | uvx --from git+https://github.com/parttimegod/kvkk-maskeleme kvkk-maskeleme
```

With no file argument the CLI reads stdin.

For a checkout:

```bash
git clone https://github.com/parttimegod/kvkk-maskeleme
cd kvkk-maskeleme
uv sync --locked --all-extras
uv run kvkk-maskeleme demo.txt -o masked.txt
```

In masking mode, masked text goes to stdout or to `-o`, and counts and warnings go to stderr. With `--sadece-incele`, the report goes to stdout. Files use UTF-8. [demo.txt](demo.txt) is a generated court-document example. Its name, court and case number remain visible in the default output.

## Detection scope

| Type | Method and supported scope |
| --- | --- |
| TC, VKN | Number patterns and check digits; separator tolerance and limited OCR repair |
| IBAN | Turkish IBAN pattern and mod-97; spaces, dots and hyphens |
| Card | 16-digit pattern and Luhn check |
| Phone | Turkish mobile-number formats |
| Plate | Turkish province codes and uppercase plate letters |
| Email | Address pattern |
| Passport, birth date, SGK | Value immediately following a recognised field label |
| Name, address, organisation | Optional model, with surname and address heuristics |

Repeated values with the same type and spelling share a placeholder. Numbering starts again for each call and skips placeholders already in the input. Different spellings, and a full name versus a surname, get separate placeholders.

After replacement, the same pattern detector scans the output, and `SizintiHatasi` is raised if it finds a remaining supported pattern. This catches some replacement failures, but it shares the detector's blind spots and does not recheck name or address findings from the model.

## Library and model

```python
from kvkk_maskeleme import geri_al, maskele

original = "Telefon: 0532 000 00 00"
result = maskele(original)
print(result.metin)
assert geri_al(result.metin, result.eslesme) == original
```

`result.eslesme` maps each placeholder back to its original value, which is what makes the masking reversible. The CLI writes that map only when `--esleme mapping.json` is given. The map holds personal data, so keep it apart from any shared output.

The model path needs an Ollama server with an installed model:

```python
from kvkk_maskeleme import OllamaSaglayici, maskele

provider = OllamaSaglayici(model="<installed-model-tag>", baglam=8192)
result = maskele(original, saglayici=provider)
print(result.uydurma, result.model_bicim_hatasi)
```

The provider sends the document to its configured address, which defaults to localhost. It asks the model for verbatim expressions and then locates each one in the source. Expressions that do not appear in the source are discarded and reported in `uydurma`. Malformed JSON sets `model_bicim_hatasi`, and the result then contains only pattern findings.

See [DESIGN.md](DESIGN.md) for overlap rules and the surname and address heuristics.

## Special-category review

`incele` flags dictionary matches and, when a provider is given, model findings. The topics are health, convictions, religion and other special-category subjects. It does not remove those passages. A category is a review hint, not a legal determination. No findings does not establish that a document is clear.

```bash
uv run kvkk-maskeleme demo.txt --sadece-incele --json
uv run kvkk-maskeleme demo.txt --kati -o masked.txt
```

Exit codes are `0` for a completed operation, `1` for a masking verification failure or an input error, and `2` when `--kati` finds special-category indicators. Argument errors from argparse also exit with `2`, so check the message as well as the code. In masking mode, `--kati` writes the masked output before it returns `2`, so a script must check the exit code before using the file.

## Local HTTP API

The optional FastAPI adapter exposes `POST /mask`. It uses the pattern layer only.

```bash
uv run --locked --extra api uvicorn kvkk_maskeleme.api:app --host 127.0.0.1 --port 8000 --no-access-log
```

A successful response contains `masked_text`, `counts`, `special_categories` and `manual_review_required`, which is always `true`. Errors return a body with a single `error` field. The response omits the restore map. Input is limited to 100,000 characters and a 1 MiB body. [API.md](API.md) describes the request format and error behaviour.

## Evaluation and tests

```bash
uv run --locked --extra api pytest
uv run --locked --extra api ruff check .
uv run python -c 'from kvkk_maskeleme.olcum import calistir; print(calistir(20).tablo())'
```

The generated corpus exercises eleven document templates, built by `src/kvkk_maskeleme/sentetik.py`. Identifier recall requires an exact match on type, position and value. The clean-text false-positive count covers special-category flags only.

[MEASUREMENT.md](MEASUREMENT.md) records the scope and results. The separate eight-sentence special-category test set has seven expected failures, so read the generated-corpus results alongside those misses. CI uses fake model responses; live Ollama evaluation is run separately.

## Limits

- Masked output still needs review before it is shared. Context and unsupported identifiers can identify someone.
- Names and free-text addresses are found only through the optional model, which the CLI and the HTTP adapter do not use.
- The generated corpus comes from the tool's own templates, so its scores show how the tool handles those templates, not real documents.
- Phone detection covers Turkish mobile-number formats. Card detection covers 16-digit numbers only.
- Passport, birth date and SGK values are found only directly after a recognised label. Unlabelled values can be missed.
- Check digits show that a number is well formed, not who it belongs to. Invalid checksums and unsupported formats can remain in the output.
- Surname spreading cannot tell apart different people or places that share a word.
- Address extension covers only supported street and number chains.
- Case numbers and incident details can identify a person. The tool does no risk assessment for them.
- Special-category detection matches dictionary roots and cannot recognise paraphrases.
- Deleting the restore map alone does not make data anonymous. The rest of the document and other available data still matter. The [KVKK Authority's explanation](https://www.kvkk.gov.tr/Icerik/8363/Kisisel-Verilerin-Silinmesi-Yok-Edilmesi-Veya-Anonim-Hale-Getirilmesi) describes anonymisation in terms of whether a person can still be identified. This tool does not assess that risk.
- The HTTP adapter has no authentication, multi-user support or deployment settings. Use it locally.
- Model format errors are reported through `model_bicim_hatasi`. The library does not stop your pipeline for you.

## Roadmap

- Measure identifier precision and name/address false positives separately. Clean-text checks currently count only special-category flags.
- Build a wider special-category test set, with varied wording and clean counter-examples, before adding dictionary terms.
- Re-measure model results with position-based scoring. Older figures cannot be compared directly with new reports.
- Measure OCR damage on a real scanned dataset, used under terms that allow it. Synthetic damage does not match real scan distributions.
- Add an option that writes no file when `--kati` finds indicators, and a clearer way for callers to stop on model format errors.
- Consider a PyPI release and an MCP adapter, but only if there is demand.

## How this was built

AI coding agents wrote most of the code under my direction. I decided what the tool should detect and accepted or rejected each change.

## License

MIT
