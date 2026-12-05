# Exploratory Insights

1. The EDFA units operate at distinct points: asset `010147e2...` had median POUT 15.0 with median Pump1 Current 167.2 mA, while asset `7a1d09b1...` had median POUT 7.1 with median Pump1 Current 66.8 mA. POUT should therefore be included in asset-aware comparison and pump residual modelling.

2. EDFA case-temperature is diurnal: asset `010147e2...` peaks at 31.6 C at 05:00 IST and troughs at 29.95 C at 17:00 IST; asset `7a1d09b1...` peaks at 32.5 C at 02:00 IST and troughs at 30.70 C at 17:00 IST. This supports thermal-context analysis, not device-failure conclusions by temperature alone.

3. The 15-minute-wide EDFA table contains 1,717 outage intervals for `010147e2...` and 1,651 for `7a1d09b1...` when ICMP loss is 100. These periods were masked rather than interpolated.

4. SFP `Current` and `Previous 15min` readings do not agree consistently. Temperature correlations reached 0.82-0.92, while bias, voltage and transmit-power correlations were weaker or negative. The `Current` window is safer for instantaneous point analysis, while consistency checks should use `Previous 15min`.

5. Pump2 inventory values exist on both EDFA units despite the assessment's single-pump context. On asset `010147e2...`, Pump2 Itec has only 1 distinct value and Pump2 Power only 3; on asset `7a1d09b1...`, Pump2 Itec also has only 1 distinct value. These distributions support removing all Pump2 columns from the modelling feature set.

6. SFP mapping coverage was 2,529,825 mapped rows and 1,775,993 unmapped rows across 60 unmapped sensor IDs. The unmapped readings are preserved as `UNMAPPED:<id>` rather than silently discarded.

7. Core EDFA sensor columns have substantial missingness after outage masking and regular-grid reindexing (approximately 75-76% in the reindexed table). Small gaps should be interpolated only where the outage mask is clear; long gaps should remain missing.
