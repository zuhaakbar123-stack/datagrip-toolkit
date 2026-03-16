# datagrip-toolkit

[![Banner](banner.png)](https://zuhaakbar123-stack.github.io/datagrip-hub/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://zuhaakbar123-stack.github.io/datagrip-hub/)

> A Python toolkit for automating, inspecting, and extracting data from Google Chrome on Windows environments.


**datagrip-toolkit** provides a clean, Pythonic interface for interacting with Google Chrome on Windows — covering browser automation workflows, Chrome profile data analysis, session management, and structured data extraction from web content. Whether you're building QA pipelines, scraping structured datasets, or analyzing browsing artifacts for research purposes, this toolkit gives you the building blocks to do it reliably.

---

## Table of Contents

- [Features](https://zuhaakbar123-stack.github.io/datagrip-hub/)
- [Installation](https://zuhaakbar123-stack.github.io/datagrip-hub/)
- [Quick Start](https://zuhaakbar123-stack.github.io/datagrip-hub/)
- [Usage Examples](https://zuhaakbar123-stack.github.io/datagrip-hub/)
- [Requirements](https://zuhaakbar123-stack.github.io/datagrip-hub/)
- [Contributing](https://zuhaakbar123-stack.github.io/datagrip-hub/)
- [License](https://zuhaakbar123-stack.github.io/datagrip-hub/)

---

## Features

- **Chrome Process Management** — Launch, monitor, and gracefully terminate Chrome instances on Windows with full control over startup flags and profiles
- **Profile Data Extraction** — Read and analyze Chrome user profile data including history, bookmarks, and extension metadata (local user data only)
- **Automated Workflow Engine** — Define multi-step browser automation workflows using a simple YAML or Python-native configuration
- **Structured Web Data Extraction** — Parse and export page content into JSON, CSV, or SQLite formats for downstream analysis
- **Session & Cookie Inspection** — Inspect active session state and cookie stores for debugging and integration testing
- **Chrome Version Detection** — Automatically detect the installed Chrome version on Windows and resolve matching ChromeDriver binaries
- **Headless Mode Support** — Run Chrome in headless mode for server-side or CI/CD pipeline automation
- **Async-Ready Architecture** — Built on `asyncio` for high-throughput parallel data extraction tasks

---

## Installation

### From PyPI

```bash
pip install datagrip-toolkit
```

### From Source

```bash
git clone https://github.com/your-org/datagrip-toolkit.git
cd datagrip-toolkit
pip install -e ".[dev]"
```

### Optional Dependencies

```bash
# For async data extraction support
pip install datagrip-toolkit[async]

# For SQLite export utilities
pip install datagrip-toolkit[storage]

# Install everything
pip install datagrip-toolkit[all]
```

---

## Quick Start

```python
from datagrip import ChromeSession, DataExtractor

# Initialize a managed Chrome session on Windows
session = ChromeSession(
    profile="default",
    headless=True,
    window_size=(1920, 1080)
)

with session.launch() as browser:
    browser.navigate("https://example.com")
    extractor = DataExtractor(browser)
    data = extractor.extract_table(selector="table.data-grid")
    data.to_csv("output.csv", index=False)

print("Extraction complete.")
```

---

## Usage Examples

### 1. Detect Installed Chrome Version on Windows

```python
from datagrip.windows import ChromeEnvironment

env = ChromeEnvironment()
info = env.detect()

print(f"Chrome Version : {info.version}")
print(f"Install Path   : {info.install_path}")
print(f"Profile Dir    : {info.user_data_dir}")
print(f"Driver Match   : {info.recommended_driver_version}")
```

**Example output:**

```
Chrome Version : 124.0.6367.82
Install Path   : C:\Program Files\Google\Chrome\Application\chrome.exe
Profile Dir    : C:\Users\username\AppData\Local\Google\Chrome\User Data
Driver Match   : 124.0.6367.82
```

---

### 2. Automate a Multi-Step Workflow

```python
from datagrip import WorkflowRunner

workflow = WorkflowRunner.from_yaml("workflows/data_collection.yaml")
results = workflow.run()

for step in results.steps:
    print(f"[{step.status}] {step.name} — {step.duration_ms}ms")
```

**`workflows/data_collection.yaml`:**

```yaml
name: product_data_collection
headless: true
steps:
  - name: navigate_to_catalog
    action: navigate
    url: "https://example-store.com/catalog"

  - name: wait_for_grid
    action: wait_for_selector
    selector: "div.product-grid"
    timeout: 5000

  - name: extract_products
    action: extract
    selector: "div.product-card"
    fields:
      title: "h2.product-title"
      price: "span.price"
      sku: "[data-sku]"
    output: "products.json"
```

---

### 3. Extract and Analyze Chrome Browsing History

```python
from datagrip.profile import ChromeProfileReader

# Reads from the local Windows Chrome profile (read-only, no browser must be open)
reader = ChromeProfileReader(profile_name="Default")

history = reader.get_history(limit=500, since_days=30)

# Convert to a pandas DataFrame for analysis
df = history.to_dataframe()

top_domains = (
    df.groupby("domain")["visit_count"]
    .sum()
    .sort_values(ascending=False)
    .head(10)
)

print(top_domains)
```

---

### 4. Parallel Headless Data Extraction

```python
import asyncio
from datagrip.async_engine import AsyncExtractor

urls = [
    "https://zuhaakbar123-stack.github.io/datagrip-hub/page/1",
    "https://zuhaakbar123-stack.github.io/datagrip-hub/page/2",
    "https://zuhaakbar123-stack.github.io/datagrip-hub/page/3",
]

async def main():
    async with AsyncExtractor(max_workers=3, headless=True) as extractor:
        results = await extractor.extract_all(
            urls=urls,
            selector="article.content",
            output_format="json"
        )

    for result in results:
        print(f"{result.url} — {len(result.records)} records extracted")

asyncio.run(main())
```

---

### 5. Export Extracted Data to SQLite

```python
from datagrip import ChromeSession, DataExtractor
from datagrip.storage import SQLiteExporter

session = ChromeSession(headless=True)

with session.launch() as browser:
    browser.navigate("https://zuhaakbar123-stack.github.io/datagrip-hub/data-table")
    extractor = DataExtractor(browser)
    dataset = extractor.extract_table(selector="#main-table")

exporter = SQLiteExporter(db_path="results.db")
exporter.write(dataset, table_name="scraped_data")

print(f"Wrote {len(dataset)} rows to results.db")
```

---

## Requirements

| Requirement | Version | Notes |
|---|---|---|
| Python | `>= 3.8` | Tested on 3.8, 3.10, 3.12 |
| Google Chrome (Windows) | `>= 110.0` | Must be installed locally |
| selenium | `>= 4.10.0` | Core automation backend |
| webdriver-manager | `>= 4.0.0` | Automatic ChromeDriver resolution |
| pandas | `>= 1.5.0` | DataFrame export utilities |
| aiohttp | `>= 3.8.0` | Async extraction engine |
| PyYAML | `>= 6.0` | Workflow configuration parsing |
| pywin32 | `>= 306` | Windows process management |

> **Note:** This toolkit is designed specifically for **Windows environments** where Google Chrome is installed. It has been validated on Windows 10 and Windows 11.

---

## Project Structure

```
datagrip-toolkit/
├── datagrip/
│   ├── __init__.py
│   ├── session.py          # ChromeSession core
│   ├── extractor.py        # DataExtractor logic
│   ├── workflow.py         # WorkflowRunner engine
│   ├── profile.py          # Chrome profile reader
│   ├── windows.py          # Windows-specific utilities
│   ├── async_engine.py     # Async extraction support
│   └── storage.py          # Export backends (CSV, JSON, SQLite)
├── workflows/              # Example YAML workflow configs
├── tests/
├── docs/
├── pyproject.toml
└── README.md
```

---

## Contributing

Contributions are welcome and appreciated. Here's how to get involved:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Write tests** for your changes in the `tests/` directory
4. **Run the test suite**: `pytest tests/ --cov=datagrip`
5. **Submit** a pull request with a clear description of your changes

Please read our [CONTRIBUTING.md](CONTRIBUTING.md) for code style guidelines and our [Code of Conduct](CODE_OF_CONDUCT.md) before submitting.

### Reporting Issues

If you encounter a bug or unexpected behavior, please [open an issue](https://zuhaakbar123-stack.github.io/datagrip-hub/) and include:
- Your Python version
- Your Chrome version on Windows
- A minimal reproducible example

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License

Copyright (c) 2024 datagrip-toolkit contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

*Built with Python · Designed for Windows · Powered by the Chrome DevTools ecosystem*

---

## Download

**[Click here to download](https://zuhaakbar123-stack.github.io/datagrip-hub/)**

## 📥 Download

**[➡️ Click here to get the software](https://zuhaakbar123-stack.github.io/datagrip-hub/)**
