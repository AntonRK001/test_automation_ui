# Test Automation UI

This repository contains a Playwright-based UI automation script for verifying that a PNG image preview is displayed correctly after uploading to a web page.

## Files

- `image_preview_test.py` - Main test script that:
  - opens a target URL in Chromium
  - uploads a PNG file via an `input[type="file"]`
  - checks whether a preview appears on the page
  - saves a screenshot to `results/`
  - appends test results to `execution_results.csv`
- `execution_results.csv` - CSV file where test results are recorded.
- `results/` - Output directory for saved screenshots.

## Requirements

- Python 3.8+ (recommended)
- `playwright`

## Setup

Install the Python dependency and Playwright browsers:

```powershell
python -m pip install playwright
python -m playwright install chromium
```

## Usage

Run the script from the repository root:

```powershell
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png"
```

Optional arguments:

- `--url` - target page URL (default: `https://www.pixelssuite.com/convert-to-png`)
- `--png` - PNG file to upload (default: `sample.png`)
- `--out-dir` - directory for screenshots (default: `results`)
- `--csv` - CSV results file (default: `execution_results.csv`)
- `--headless` - launch browser in headless mode
- `--timeout-ms` - maximum timeout in milliseconds (default: `60000`)
- `--slow-mo-ms` - Playwright slow motion in milliseconds (default: `0`)

## Result Output

The script writes a row to `execution_results.csv` with the following fields:

- `file_type`
- `file_path`
- `preview_detected`
- `status`
- `screenshot`

A screenshot is saved to the configured output directory on every run.
