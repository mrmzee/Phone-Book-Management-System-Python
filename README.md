<p align="center">
  <img src="docs/banner.png" alt="Phone Book running in a terminal" width="100%" />
</p>

# Phone Book

[![CI](https://github.com/mrmzee/Phone-Book-Management-System-Python/actions/workflows/ci.yml/badge.svg)](https://github.com/mrmzee/Phone-Book-Management-System-Python/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A small command-line phone book in Python that keeps contacts in a JSON file. [Video demo](https://youtu.be/LMo8FGahBnI).

## Features

- Add a contact: first name, last name, phone number, age and country
- Find a contact by phone number
- Contacts are saved to `contacts.json` on your computer

## Getting started

You need Python 3.10 or newer. The app itself has no dependencies.

```bash
git clone https://github.com/mrmzee/Phone-Book-Management-System-Python.git
cd Phone-Book-Management-System-Python
python project.py
```

## Usage

```text
1. Add contact
2. Find contact by phone number
3. Exit
Enter your choice:
```

## Tests

```bash
pip install -r requirements.txt
pytest
```

## Project structure

| File | Contents |
| --- | --- |
| `project.py` | Loading, saving, adding and finding contacts, and the menu |
| `test_project.py` | pytest tests |
| `requirements.txt` | Test dependency |

## Contributing

Issues and pull requests are welcome. Please read the [contributing guide](https://github.com/mrmzee/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/mrmzee/.github/blob/main/CODE_OF_CONDUCT.md). Report vulnerabilities privately, as described in the [security policy](https://github.com/mrmzee/.github/blob/main/SECURITY.md).

## License

[MIT](LICENSE). Changes are listed in the [changelog](CHANGELOG.md).
