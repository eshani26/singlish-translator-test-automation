# Singlish to Sinhala Translator - Test Automation

Automated UI tests that check how accurately a web translator converts Singlish text to Sinhala.

## What it does
- Reads 50 test cases from an Excel file
- Types each input into the translator using Playwright
- Compares the actual output with the expected Sinhala text
- Writes the output and PASS/FAIL status back to Excel

## Result
All 50 recorded cases are marked FAIL. The cases were chosen to expose weaknesses, and the comparison is strict, so small spelling or spacing differences also fail.

## Tech stack
Python, Playwright, OpenPyXL

## Run it
    cd IT23139930
    pip install -r IT23139930_Requirment.txt
    playwright install
    python IT23139930_test_automation.py --excel "IT23139930.xlsx" --url "https://www.pixelssuite.com/chat-translator"

University assignment (IT3040), SLIIT.
