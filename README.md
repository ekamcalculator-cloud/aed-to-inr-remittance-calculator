# AED to INR Remittance Math & Helper

A lightweight reference and JavaScript helper for calculating net INR payouts from UAE Dirham (AED) transfers after FX spread and transfer fees.

- **Live Converter:** [AED to INR Converter](https://ekamcalculator.com/aed-to-inr-converter/)
- **Platform:** [Ekam Calculator](https://ekamcalculator.com/)

## Formula
- **Gross INR** = `AED * midMarketRate`
- **Effective Rate** = `midMarketRate * (1 - spreadPercent / 100)`
- **Net INR** = `(AED * effectiveRate) - flatFeeInr`

## Common Remittance Scenarios (Illustrative)
Use these brackets to test salary transfers, rent splits, or family remittances:
- **1500 AED to INR** — typical small/monthly top-up check
- **2200 AED to INR** — mid-range remittance check
- **9000 AED to INR** — larger transfer / multi-bill comparison
- **Today Dirham rate in India** — always pull a live quote right before initiating a transfer, since bank/exchange spreads vary by channel.

## Quick Usage
```js
const { calculateNetInr } = require("./converter");

const result = calculateNetInr({
  aedAmount: 1500,
  midMarketRate: 23.1, // pass current reference rate
  spreadPercent: 1.2,
  flatFeeInr: 0,
});

console.log(result);
