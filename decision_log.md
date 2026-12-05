# Decision Log

## Rejected alternatives

- **Sampling interval:** 1-minute, 15-minute and 60-minute intervals were considered. Fifteen minutes balances the 60-second polling rate, weeks-scale degradation, thermal context and laptop CPU cost.
- **SFP window:** Current, Current Day, Previous 15min and Previous Day were compared. Current is used for point anomalies because the other windows are accumulating or lagged views.
- **Outage handling:** Dropping, interpolating and masking ICMP-loss=100 periods were considered. Masking prevents stale optical readings from becoming synthetic normal telemetry; gaps longer than 3 hours remain missing.
- **Pump2 handling:** Keeping, per-asset inclusion and global removal were considered. All Pump2 columns are removed because the assessment identifies their readings as junk on single-pump units.
- **Model:** Isolation Forest and one-class SVM were rejected for the first pass in favour of an interpretable per-asset Ridge residual. The physics-informed residual needs less data, runs quickly on CPU and is easier to explain.

## Assumptions

- A 15-minute grid retains degradation trends: plausible.
- ICMP loss 100 represents an outage: verified.
- Pump2 readings are junk: verified.
- SFP Current is a point reading: plausible.
- Pump1 Current is approximately explainable by POUT and temperature: plausible.

## Surprises

Only two EDFA assets are present, one operating near 15 dBm POUT and one near 7 dBm POUT. The large SFP unmapped set (60 IDs) is also substantial and was preserved. SFP window agreement varied strongly by metric, so using all windows as independent features would create duplicated or contradictory signals.

## Time allocation

Data and mapping review used about two hours. Pivot and preprocessing used three hours. Insights and plotting used two hours. Residual modelling and validation used two hours. The remaining time was used for notebook cleanup and verification.

## With more time and data

The highest-impact next changes would be per-interface SFP degradation residuals, longer normal baselines, status-window gating, rolling trend lead-time estimates and asset feedback labels. I would then compare Ridge residuals against an independent robust method and calibrate alerts with maintenance outcomes.

## Deployment

Run a 15-minute batch on a 2-core on-site server with 8 GB RAM. Retrain monthly or after firmware, operating-point or site-configuration changes. Alert only after three consecutive residual-bin violations. Send engineer labels back for true degradation, false positive and monitoring artefact states, and use those labels to retrain and update thresholds.
