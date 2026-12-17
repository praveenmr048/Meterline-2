# Testing - How I Tested Meterline

## Test 1: Basic Calculation
- Input: GPT-4o, 100000 requests, 2000 tokens, Cache 40%
- Expected: Current $1600, Optimized ~$36
- Result: PASS - Got $1600 -> $36.48, Saved 98%

## Test 2: Different Model
- Input: Claude Sonnet 4, 50000 requests, 1000 tokens
- Expected: Cost should change with model price
- Result: PASS - Cost changed correctly

## Test 3: Zero Input
- Input: 0 requests
- Expected: Cost $0, No crash
- Result: PASS

## Test 4: Save Report
- Input: Email praveenmr048@gmail.com, Click Save
- Expected: Report appears in Saved Reports
- Result: PASS - Report saved, Share Link shown

## Test 5: Mobile Test
- Device: Android Mobile, Chrome
- Expected: Calculator fits screen, buttons work
- Result: PASS - Tested on mobile, all working

## Test 6: Live Link Test
- Link: https://praveenmr048.github.io/Meterline-2/
- Result: PASS - Site loads, Calculator works
