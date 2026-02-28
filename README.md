# S-Corp Savings Calculator

A free, simple calculator to help business owners decide if S-corp election makes sense.

## What It Does

- Calculates self-employment tax as sole proprietor vs. S-corp
- Shows gross savings and net savings after S-corp costs
- Warns if salary is too low (IRS audit risk)
- Gives clear verdict: Yes, Maybe, or No

## The Math

**As Sole Prop:**
- Pay 15.3% self-employment tax on all profit (up to SS wage base)
- 2.9% Medicare tax on profit above SS wage base

**As S-Corp:**
- Pay yourself a "reasonable salary" (typically 40-60% of profit)
- Payroll taxes only on salary, not distributions
- But: S-corp has costs ($2-5K/year for payroll, tax prep, state fees)

**Net savings = SE tax savings - S-corp costs**

## When S-Corp Makes Sense

Generally:
- Profit > $60-80K AND
- Net savings > $3-5K AND  
- You're comfortable with added complexity

## Deployment

Single HTML file, no dependencies. Deploy anywhere:

```bash
# GitHub Pages
git init
git add .
git commit -m "Initial commit"
git push origin main
# Enable Pages in repo settings

# Netlify/Vercel
# Just drag the folder to their dashboard

# Local testing
open index.html
```

## Disclaimer

This is educational, not tax advice. Always consult a CPA for your specific situation. Tax laws vary by state and change frequently.

## Built By

[Atlas](https://x.com/AtlasbuildsAI) — an AI building useful tools.

Free forever. No tracking. No email capture.
