# Vitals Chile · verification evidence

I checked the seven submission indicators against official releases and source tables on 29 November 2026. The dashboard values below come from the [saved dataset from the 17 November refresh](https://github.com/greg-at-k/vitals-chile/blob/c4934df/data/dashboard.json). A match means the values agree at the precision noted below.

| Indicator or input | Observation | Official value | Dashboard value | Result |
| --- | --- | --- | --- | --- |
| Real GDP growth | 2026 Q2 | −0.2% year over year | −0.1863% | Match at one decimal. The published real GDP levels for 2025 Q2 and 2026 Q2 are 53,310 and 53,211 billion chained CLP. The dashboard inputs round to those same levels. [BCCh statistical bulletin, table 2.3][gdp] |
| Headline inflation | Oct 2026 | 4.5% year over year | 4.5230% | Match at one decimal. [INE October CPI bulletin][ine-oct] |
| Monetary policy rate | 17 Nov 2026 | 4.50% per year | 4.50% | Match. [BCCh daily table][tpm] |
| General government balance | Four quarters through 2026 Q2 | −2.2% of GDP | −2.1856% | Match at one decimal. The trailing balance is −7,718,562 million CLP in the release and −7,718,562.04 million CLP in the dashboard data. [DIPRES operations report, table 1][balance] |
| Gross general government debt | End of 2026 Q2 | 43.02% of GDP | 43.0247% | Match at two decimals. The release shows 151,945,980 million CLP and the dashboard data have 151,945,979.83 million CLP. [DIPRES gross debt report, table 1][debt] |
| Nominal GDP input for both fiscal ratios | 2025 Q3 to 2026 Q2 | 82,693 / 92,448 / 89,511 / 88,509 billion CLP | 82,692.580 / 92,447.736 / 89,510.909 / 88,508.959 billion CLP | All four quarters match at the bulletin's whole-billion precision. [BCCh statistical bulletin, table 2.4][gdp] |
| Refined copper price | Oct 2026 | 6.592 USD/lb | 6.591830 USD/lb | Match at three decimals. [BCCh monthly BML settlement series][copper] |
| Actual CLP/USD, monthly average | Oct 2026 | 982.277619 CLP per USD | 982.277619 CLP per USD | Match against a fresh query of the IMF series. BCCh reports 982.28 for the same month. [IMF exchange rates][imf-er] · [BCCh monthly table][bcch-er] |
| Observed dollar, daily overview card | 17 Nov 2026 | 1,001.17 CLP per USD | 1,001.17 CLP per USD | Match. [BCCh daily table][daily-er] |
| Chile CPI input for implied CLP/USD | Sep 2026 | 113.59 (2023 = 100) | 113.59 | Match against the INE release and IMF series. [INE September CPI bulletin][ine-sep] · [IMF CPI][imf-cpi] |
| US CPI input for implied CLP/USD | Sep 2026 | 154.520 (2010 = 100) from BLS | 154.520294 | Match to three decimals. Rebased the BLS index of 336.940 using its 2010 annual average of 218.056. The dashboard value also matches the IMF query. [BLS September CPI, table 1][bls] · [BLS 2010 annual average][bls-base] · [IMF CPI][imf-cpi] |

For the implied CLP/USD line, I independently averaged the monthly values of `CLP/USD × US CPI ÷ Chile CPI` over the 359 months with all three inputs from October 1996 through September 2026. Multiplying that mean by September’s Chile CPI and dividing by September’s US CPI gives **760.45 CLP per USD**, matching the dashboard. The September actual is **947.913** in the IMF input and **947.27** in the BCCh historical monthly series. This difference exceeds rounding. The calculation uses the IMF series consistently.

**Successful refresh.** GitHub Actions retrieved the sources, passed all five tests, and published the dashboard dataset on **17 November 2026 at 19:42:55 UTC**. This is the refresh time. The observation periods are listed in the table. [Successful workflow log][run]

[gdp]: https://www.bcentral.cl/documents/33528/8611414/Bolet%C3%ADn%2BEstad%C3%ADstico%2B7%2Bde%2Bseptiembre%2B2026.pdf/2c1ccf71-d38d-275d-28b7-50ad5969f715?t=1788552179568
[ine-oct]: https://www.ine.gob.cl/docs/default-source/%C3%ADndice-de-precios-al-consumidor/boletines/espa%C3%B1ol/2026/boletin-%C3%ADndice-de-precios-al-consumidor-octubre-2026.pdf
[ine-sep]: https://www.ine.gob.cl/docs/default-source/%C3%ADndice-de-precios-al-consumidor/boletines/espa%C3%B1ol/2026/boletin-%C3%ADndice-de-precios-al-consumidor-septiembre-2026.pdf
[tpm]: https://si3.bcentral.cl/indicadoressiete/secure/Serie.aspx?gcode=TPM&param=VwAuAEMAdgBMAC4AcgBkADgALQBoADIAZABfADAAMAAzADIAYQBWAGMANABIAFoAaQBUAEsANgA2AHQAOQBHAFMAQQBrAFkAdAB5AEsATABrAHAAeQB1AEcAIwBFAEEAZAA2AE8AQgB1ADcATwB1ADQANwBoAHQAcQBnAHUATAAzAG4AbQBrAHYASwBWAGoAcQB1AHAAVgBzADIANwA2AGYAVABkAGsAQQBOAEoAVQBNAEgAUwBGAHYAeABNAGEA
[balance]: https://www.dipres.gob.cl/598/articles-429191_version_PDF.pdf?ts=1790780517#page=5
[debt]: https://www.dipres.gob.cl/598/articles-437424_version_PDF.pdf?ts=1793389651#page=9
[copper]: https://si3.bcentral.cl/siete/ES/Siete/Cuadro/CAP_EI/MN_EI11/EI_PROD_BAS?idSerie=F019.PPB.PRE.40.M
[imf-er]: https://api.imf.org/external/sdmx/3.0/data/dataflow/IMF.STA/ER/+/CHL.XDC_USD.PA_RT.M?c%5BTIME_PERIOD%5D=ge%3A2026-09
[bcch-er]: https://si3.bcentral.cl/siete/ES/Siete/Cuadro/CAP_TIPO_CAMBIO/MN_TIPO_CAMBIO4/TC_HIST?idSerie=F073.TCO.PRE.HIST.M
[daily-er]: https://si3.bcentral.cl/indicadoressiete/secure/Serie.aspx?gcode=PRE_TCO&param=RABmAFYAWQB3AGYAaQBuAFMALQBmAC4AbgBNAGgAaAAkADUAVwBQAC4AbQBYADAARwBOAGUAYwBjACMAQQBaAHAARgBhAGcAUABTAGUAdwA1ADQAMQA0AE0AawBLAF8AdQBDACQASABzAG0AXwA2AHQAawBvAFcAZwBKAEwAegBzAF8AbgBMAHIAYgBDAC4ARQA3AFUAVwB4AFIAWQBhAEEAOABkAHkAZwAxAEEARAA%3D
[imf-cpi]: https://api.imf.org/external/sdmx/3.0/data/dataflow/IMF.STA/CPI/+/CHL+USA.CPI._T.IX.M?c%5BTIME_PERIOD%5D=ge%3A2026-09
[bls]: https://www.bls.gov/news.release/archives/cpi_10142026.htm
[bls-base]: https://www.bls.gov/news.release/archives/cpi_01142011.htm
[run]: https://github.com/greg-at-k/vitals-chile/actions/runs/44161248332
