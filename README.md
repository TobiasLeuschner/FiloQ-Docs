# FiloQ documentation

User documentation for **FiloQ**, the filament inventory for 3D printing on iPhone, iPad and Android:
on its own on your device, or as a client for [Spoolman](https://github.com/Donkie/Spoolman). It also
covers [FiloQ Spoolman](https://github.com/TobiasLeuschner/FiloQ-Spoolman), the Spoolman fork with
sign-in and stocktakes.

📖 **Read it at [docs.filoq.de](https://docs.filoq.de)**, or browse the Markdown here:

- 🇬🇧 [English](docs/en/index.md)
- 🇩🇪 [Deutsch](docs/de/index.md)

Website: [filoq.de](https://www.filoq.de) · Contact: info@filoq.de

> FiloQ is an unofficial client and is not affiliated with the Spoolman project. This repository holds
> the documentation only; the app's source code is not public.

## Contributing

Found a mistake or something unclear? Open an issue or a pull request.

- English pages are in `docs/en/`, German pages in `docs/de/`. Please change both languages, or say
  in the pull request which one is missing.
- The site is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and published
  to GitHub Pages on every push to `main` (`.github/workflows/docs.yml`).

Preview locally:

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
```

A new page needs an entry in `nav` in `mkdocs.yml`: the English one at the bottom, the German one
under `plugins → i18n → languages → de → nav`.
