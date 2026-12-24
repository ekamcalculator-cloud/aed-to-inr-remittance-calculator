# AED to INR Remittance Math & Helper

A lightweight reference for calculating net INR payouts from UAE Dirham (AED) transfers after FX spread and transfer fees.

- **Live Converter:** [AED to INR Converter](https://ekamcalculator.com/aed-to-inr-converter/)
- **Website:** [Ekam Calculator](https://ekamcalculator.com/)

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
