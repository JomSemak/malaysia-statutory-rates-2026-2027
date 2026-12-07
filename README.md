# Malaysia Statutory Rates, Tax Brackets & Financial Formulas (2026–2027)

[![Verified](https://img.shields.io/badge/Verified-Dec%202026-059669)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-2563eb)](LICENSE)
[![Live Calculators](https://img.shields.io/badge/Live%20Calculators-JomSemak.com-0b1a54)](https://www.jomsemak.com)

A clean, machine-readable **JSON dataset** and developer reference for **Malaysia's official 2026–2027 statutory rates, tax brackets, payroll ceilings, civil service SSPA salary scales, energy tariffs, and vehicle road tax schedules**.

Maintained by **[JomSemak](https://www.jomsemak.com)** — a free, privacy-first Malaysian utility platform with 81 browser-local calculators, live official trackers, and printable A4 templates in English, Bahasa Melayu, and Simplified Chinese.

- 📦 **Machine-readable JSON:** [`data/malaysia-rates-2026-2027.json`](data/malaysia-rates-2026-2027.json)
- 🧪 **Zero-dependency JS helper:** [`examples/calculate.js`](examples/calculate.js)
- 🤖 **AI / LLM structured digest:** [`https://www.jomsemak.com/llms.txt`](https://www.jomsemak.com/llms.txt)
- 🧩 **Free embeddable live widgets:** [`https://www.jomsemak.com/embed`](https://www.jomsemak.com/embed)

---

## 1. Key Malaysian Benchmarks (Verified Dec 2026)

| Benchmark | Official Rate | Effective / Announced | Interactive Tool |
|---|---:|---|---|
| **BNM Overnight Policy Rate (OPR)** | **2.75% p.a.** | Held at 5 Nov 2026 MPC (next: 21 Jan 2027) | [FD & BNM OPR Calculator](https://www.jomsemak.com/daily-rates/fd-rates) |
| **EPF / KWSP Dividend (FY2025)** | **6.15%** (Conv. & Shariah) | Announced 28 Feb 2026 | [EPF & Account 3 Calculator](https://www.jomsemak.com/savings-investments/epf-fleksibel) |
| **ASB Income Distribution (FY2025)** | **5.75 sen/unit** (5.20 + 0.55 bonus) | Announced 19 Dec 2025 | [ASB / TH / FD Calculator](https://www.jomsemak.com/savings-investments/asb-fd) |
| **Tabung Haji Profit Distribution (FY2025)** | **3.50%** (after zakat) | Announced 18 Mar 2026 | [ASB / TH / FD Calculator](https://www.jomsemak.com/savings-investments/asb-fd) |
| **PIDM Deposit Protection** | **RM 250,000** / depositor / bank | Active | [Compare Returns Calculator](https://www.jomsemak.com/savings-investments/compare-returns) |

---

## 2. Payroll & Labour Statutory Rates (2026–2027)

| Item | Statutory Rule | Interactive Tool |
|---|---|---|
| **National Minimum Wage** | **RM 1,700 / month** | [Net Salary Calculator](https://www.jomsemak.com/hr-payroll/salary) |
| **EPF (Malaysian Citizens < 60)** | Employee **11%** · Employer **13%** (≤ RM 5,000) / **12%** (> RM 5,000) | [EPF Retirement Calculator](https://www.jomsemak.com/savings-investments/epf) |
| **EPF Three-Account Split** | **75%** Akaun Persaraan · **15%** Akaun Sejahtera · **10%** Akaun Fleksibel | [Akaun Fleksibel Simulator](https://www.jomsemak.com/savings-investments/epf-fleksibel) |
| **Foreign Worker Mandatory EPF** | **2% Employer + 2% Employee** (effective Oct 2025; domestic helpers exempt) | [Foreign Worker Payroll](https://www.jomsemak.com/hr-payroll/foreign-worker) |
| **SOCSO (PERKESO) & EIS (SIP) Ceiling** | **RM 6,000 / month** insured wage cap (EIS: 0.2% + 0.2%) | [Salary & Payslip Generator](https://www.jomsemak.com/hr-payroll/payslip) |
| **HRD Corp Levy** | **1.0%** mandatory (≥ 10 Malaysian employees); 0.5% voluntary (5–9) | [HRD Corp Levy Calculator](https://www.jomsemak.com/hr-payroll/hrdf-levy) |

---

## 3. LHDN Income Tax — YA 2026 vs YA 2027 (Budget 2027)

Key **Budget 2027 (YA 2027)** changes reflected in `data/malaysia-rates-2026-2027.json`:
- Automatic **Individual Relief** raised from RM 9,000 → **RM 12,000**
- **1% tax cut** on RM 70,001–100,000 (**19% → 18%**) and RM 100,001–150,000 (**25% → 24%**)
- Top **30%** marginal bracket starts above **RM 1,000,000** (previously RM 2,000,000)
- **SOCSO + EIS / Lindung 24** combined relief up to **RM 500** (RM 350 mandatory + RM 150 voluntary)

👉 Try live: [Malaysia Income Tax Calculator (YA 2025–2027)](https://www.jomsemak.com/tax-business/income-tax) · [Bonus & PCB Calculator](https://www.jomsemak.com/hr-payroll/bonus-pcb)

---

## 4. Business Tax, e-Invoice & Property Compliance

| Regulation | 2026–2027 Rule | Interactive Tool |
|---|---|---|
| **LHDN MyInvois e-Invoice (Guideline v4.8)** | Annual turnover **< RM 3,000,000 exempt** effective **1 Sept 2026**; Phase 4 (RM 3M–RM 5M) grace period runs through **31 Dec 2027** | [e-Invoice & MSIC Checker](https://www.jomsemak.com/tax-business/einvoice-check) |
| **Service Tax (SST)** | **8%** standard · **6%** (F&B, telco, parking, logistics) · Threshold RM 500k (RM 1.5M F&B) | [SST Calculator](https://www.jomsemak.com/tax-business/sst) |
| **SME Corporate Tax** | **15%** (first RM 150k) · **17%** (RM 150k–600k) · **24%** (> RM 600k) | [Corporate Tax Calculator](https://www.jomsemak.com/tax-business/corporate-tax) |
| **First-Home Stamp Duty Exemption** | **100% MOT & loan agreement exemption** up to **RM 500,000** (2026–2027) | [Stamp Duty Calculator](https://www.jomsemak.com/property-loans/stamp-duty) |
| **Tenancy Agreement Stamp Duty** | Official RM 250 rental block schedule + MyTax e-Duti Setem | [Tenancy Stamp Duty](https://www.jomsemak.com/property-loans/tenancy) |

---

## 5. SSPA Civil Service JGMM Summary (JPA Pekeliling Perkhidmatan Bil. 1/2024)

Official **Lampiran D** JGMM basic salary bands & annual KGT increments (payslip deductions capped at **60%** of gross pay):

| SSPA Grade | Old SSM Equivalent | JGMM Min (RM) | JGMM Max (RM) | Annual KGT (RM) | Grade Page |
|---|---|---:|---:|---:|---|
| **Gred 1** | N11 / N19 / W19 / KP19 | 1,500 | 4,680 | 100 | [Gred N1](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-n1) |
| **Gred 5** | N29 / U29 / W29 / FA29 | 1,650 | 6,620 | 145 | [Gred N5](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-n5) |
| **Gred 9** | DG41 / N41 / M41 / J41 | 2,250 | 11,110 | 225 | [Gred DG9](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-dg9) |
| **Gred 10** | DG44 / M44 / J44 | 3,840 | 12,150 | 250 | [Gred DG10](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-dg10) |
| **Gred 12** | DG48 / UD48 / M48 | 5,530 | 13,540 | 270 | [Gred DG12](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-dg12) |
| **Gred 13** | DG52 / DS52 | 6,210 | 14,370 | 290 | [Gred DG13](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-dg13) |
| **Gred 14** | DG54 | 6,560 | 15,360 | 320 | [Gred DG14](https://www.jomsemak.com/hr-payroll/sspa-salary/gred-dg14) |

👉 Full 35-grade simulator & 60% limit checker: [Malaysia SSPA Salary Calculator](https://www.jomsemak.com/hr-payroll/sspa-salary)

---

## 6. Energy, Subsidies & Transport (2026–2027)

- **BUDI95 Subsidised Petrol:** **RM 1.99/L** RON95 · **300 L/month** citizen quota (600–800 L verified e-hailing) → [BUDI95 Calculator](https://www.jomsemak.com/vehicles/budi95)
- **TNB RP4 Domestic Tariff:** 27.03 sen (≤ 1,500 kWh) / 37.03 sen (> 1,500 kWh) + 4.55 sen Capacity + 12.85 sen Network + RM 10 Retail (> 600 kWh) + 1.6% KWTBB (> 300 kWh) + 8% SST (> 600 kWh) → [TNB Electricity Calculator](https://www.jomsemak.com/property-loans/electricity) · [Solar ATAP ROI](https://www.jomsemak.com/property-loans/solar-roi)
- **JPJ 2026 EV Road Tax (Uniform Nationwide, Groups A–K):** e.g., 150 kW (BYD Atto 3) = **RM 160/yr**, 220 kW (Tesla Model Y) = **RM 305/yr** → [Malaysia Road Tax Calculator](https://www.jomsemak.com/vehicles/road-tax)
- **2026 Hire-Purchase Act:** Reducing-Balance Effective Interest Rate (**EIR**) replaces legacy Rule of 78 / flat-rate quoting → [Car Loan Calculator](https://www.jomsemak.com/vehicles/car-loan)
- **STR & SARA 2027 (Budget 2027):** RM 16B combined allocation · up to RM 150/mo SARA (RM 250 eKasih) · RM 100 × 2 SARA MADANI for non-STR 18+ citizens → [STR & SARA 2027 Calculator](https://www.jomsemak.com/daily-rates/str-sara)

---

## Quick Usage (Node.js)

```bash
node examples/calculate.js
```

```js
const { calcIncomeTax, calcEvRoadTax2026, calcHirePurchaseEir } = require('./examples/calculate');

calcIncomeTax(80000, '2027');       // YA 2027 resident tax
calcEvRoadTax2026(150);             // RM 160 (BYD Atto 3, 150 kW)
calcHirePurchaseEir(53910, 5.4, 9); // RM 631.35/mo (Perodua Myvi 1.5, 9 yrs)
```

---

## Live Official Malaysian Data Endpoints

If you want real-time Malaysian rates (synced with OpenDOSM, BNM, MET Malaysia & JAKIM):
- [JomSemak Daily Live Rates Hub](https://www.jomsemak.com/daily-rates/)
- [Live MET Malaysia Weather, Warnings & 16-State AQI](https://www.jomsemak.com/daily-rates/weather-live)
- [Live JB–SG Causeway Cameras & Queue](https://www.jomsemak.com/daily-rates/causeway-live)

## License

[MIT](LICENSE) — free to use in apps, research, fintech tools, and spreadsheets. Attribution to **[JomSemak.com](https://www.jomsemak.com)** is appreciated.
