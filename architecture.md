# Architecture - How Meterline Works

## Flow
User Input -> Calculator (JS) -> Cost Calculation -> Savings Suggestion -> Save to LocalStorage -> Show Report

## Files
- index.html : Full App (HTML + CSS + JS in one file)
- README.md : Project Overview
- BUILD_LOG.md : Build Steps
- PRICING.md : Model Prices
- USER_GUIDE.md : How to Use

## Calculator Logic
1. Total Tokens = Monthly Requests * Avg Tokens
2. Current Cost = (Total Tokens / 1,000,000) * Model Price
3. Cache Saving = Current Cost * (Cache % / 100) * 0.9
4. Batch Saving = Remaining Cost * 0.5 (if Batch ON)
5. Model Switch Saving = Switch to GPT-4o-mini price
6. Optimized Cost = Current - All Savings
7. Saved = Current - Optimized

## Storage
- LocalStorage key: `meterline_reports`
- Each report stores: Email, Date, Current, Optimized, Saved, Model

## Hosting
- GitHub Pages (Free)
- No Backend, No Database - Fully Frontend
- Works on Mobile + Desktop
