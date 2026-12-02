# Pre-1998 CODATA tables: extraction report

Extracted 2026-12-02 from the PDFs in `codata/drum-constants` (clone at `33702ea`), `nist/1969`, `nist/1973`, `nist/1986`.

## What was extracted

| Release | Source | Tables (PDF page) | Rows |
|---|---|---|---|
| 1969 | `1969RMP.pdf` (Taylor, Parker & Langenberg 1969; pre-CODATA) | XXXII constants (103–104), XXXIII energy conversion (105), XXXIV as-maintained units (105), XXXV x-ray scales (106) | 113 |
| 1973 | `1973JPCRD.pdf` (Cohen & Taylor 1973) | 33.1 constants (55–57), 33.2 as-maintained units and x-ray scales (58), 33.3 energy conversion (59) | 99 |
| 1986 | `codata86.pdf`, cross-checked against `1986RMP.pdf` | Table 2 constants (8–11), Table 3 maintained units and standard values (12), Table 4 energy conversion factors (13) | 203 |

Rows per table: 1969 XXXII: 53, 1969 XXXIII: 24, 1969 XXXIV: 26, 1969 XXXV: 10, 1973 33.1: 66, 1973 33.2: 10, 1973 33.3: 23, 1986 2: 133, 1986 3: 14, 1986 4: 56.

Not extracted: covariance/correlation matrices (1973 Tables 32.2, 33.4; 1986 Table 5), the 1986 summary Table 1 (a subset of Table 2), and intermediate (WQED) tables.

## Files

- `extracted_<year>.csv`: one row per printed value: quantity (verbatim, with the parent entry prefixed for indented sub-rows), symbol, value as printed, mantissa, uncertainty digits, SI unit as printed (split into power of ten and unit), cgs unit as printed, ppm as printed, a note on printing details, a **suggested** later NIST name and DRUM constant id with a mapping note, and how the row was verified.
- `extracted_<year>.txt`: the SI rows in the pre-2010 NIST layout (quantity, value(uncertainty) with `e` exponent, unit). Column positions are wider than NIST's and stated in each file's header. Duplicate quantity names are disambiguated with the symbol in brackets. cgs-only (esu) rows are only in the CSV.

Conventions: Greek letters and symbols are transliterated (`mu_0`, `hbar`, `R_inf`, `A*` for the angstrom-star), superscripts written with `^`. Values keep the printed digit grouping. Uncertainties are as printed (one-standard-deviation in the last digits in all three sources); nothing was converted. Where a 1969/1973 energy-conversion entry gives two unit lines, the first is taken as SI and the second as cgs (the column is headed only "Unit"); this is stated in the row note. 1986 prints SI only, so the cgs columns are empty for 1986.

## Verification

1. Every row was read from 400 dpi page images.
2. Double entry: each value was also searched for in independent readings of the same page. 1969/1973: tesseract OCR and the PDFs' own OCR text layer; every value was found in at least one of them (two values only after allowing for OCR noise, e.g. `(ii)` for `(11)`). 1986: all values are in the codata86 text layer, and 199 of 203 also in an OCR reading of the 1986 RMP original; the other 4 were found there with stray characters.
3. SI vs cgs (1969, 1973): the powers of ten of all 92 rows that give both agree exactly; the 8 esu values agree with the SI values within rounding, using each release's c.
4. Relations within each release (31, 32 and 33 checks for 1969, 1973 and 1986, e.g. F = N_A e, k = R/N_A, mu_B = e hbar/2m_e, a_0 = alpha/4pi R_inf, the energy conversions): residual divided by the rounding bound of the printed operands, r_B, is below 1 for all except 1973 R_inf c (r_B = 1.7, i.e. 6e-9 relative, less than 0.1 of its stated uncertainty; the digits are confirmed by both OCR readings) and 1986 -e/m_e (sign convention only).
5. 1986 Table 4: all 28 reciprocal pairs multiply to 1 within rounding (max r_B 0.94).
6. Release to release (1969 → 1973 → 1986 → 1998 NIST ASCII, 288 comparisons of mapped quantities): no change larger than 5 combined standard uncertainties or 0.1 %, apart from mu_0 1998 in the raw NIST ASCII file (issue #23).

## Mapping (suggested, for confirmation)

Mapped to a later NIST name and DRUM id: 1969 75/113, 1973 88/99, 1986 198/203. Unmapped rows are as-maintained electrical units (no later counterpart), kxu/A* scale products, h/e, e^2/h, R_inf hc/k, and the 1969 first radiation constant (defined as 8 pi hc, not 2 pi h c^2). The mapping note flags rows where the quantity matches but the unit scale, sign convention or form differs (MeV vs eV, Hz vs MHz, kmole, g_mu/2 vs g_mu, Lambda = kxu/A vs Cu x unit, Lambda* vs Angstrom star, positive magnitudes of moments that NIST later gives as negative).

## Anomalies in the sources (recorded, not corrected)

- 1969 Table XXXII: Stefan–Boltzmann SI unit printed `W m^-2 K^4` (cgs column has K^-4).
- 1969 Table XXXIV: Faraday unit printed `kmole^-` (exponent 1 missing).
- 1969 Table XXXV: the A* definition is printed with Lambda instead of Lambda*.
- 1973 Table 33.1: mu_0 printed `4pi − 12.5663706144` (the `=` looks like a dash) and its SI unit line is printed twice; minus signs of the hbar exponents are faint.
- 1986 `codata86.pdf` Table 2: Loschmidt constant unit printed `mol^-3`; the RMP original prints m^-3.
- 1986 Table 4 caption (both codata86 and RMP): example `1 eV = 806 544.10 m^-1`, while the table entry is 806 554.10(24).
- 1986 Table 2: no ppm printed for mu_e/mu_B, g_e and sigma_H2O.

## Spot-check list (for a human reader)

Rows most at risk (long digit strings, negative exponents, or confirmed by only one independent reading). PDF page numbers; printed journal pages in brackets.

1969 (`1969RMP.pdf`):
- p103 [477]: alpha 7.297351(11); mu_e/mu_B 1.0011596389(31); M_n* 1.00866520(10); R_inf 1.09737312(11); F (esu) 2.892599(16); h/2m_e 3.636947(11)
- p104 [478]: lambda_C,p 1.3214409(90); G 6.6732(31) 10^-11
- p105 [479]: R_inf 3.2898423(11) 10^15 Hz; R_0 8.20562(35) 10^-2 m^3 atm kmole^-1 K^-1; 2e/h after 1 Jan. 1969 4.835934(11); hc/e prior 1.2398433(28); gamma_p/2pi prior 4.257746(11)
- p106 [480]: V lambda(A*) 1.2398301(73)

1973 (`1973JPCRD.pdf`):
- p55 [717]: mu_0 12.5663706144
- p56 [718]: e 1.6021892(46); m_e 5.4858026(21) 10^-4 u; m_p 1.007276470(11) u; F (esu) 2.8925342(82); hbar exponent 10^-34
- p57 [719]: mu_N 5.050824(20); mu_mu 4.490474(18) and its cgs exponent 10^-23
- p58 [720]: Lambda* 1.0000205(56)
- p59 [721]: R_inf hc 2.179907(12); R_inf c 3.28984200(25); mu_B/k 0.671712(21); mu_N/h 7.622532(22); mu_N/k 3.65826(12)

1986 (`codata86.pdf`):
- p8: l_P 1.616 05(10); e^2/h 3.874 046 14(17)
- p10: lambdabar_C,n 2.100 194 45(19)
- p11: Loschmidt constant unit
- p13: 1 u = 1.492 419 09(88) x 10^-10 J
