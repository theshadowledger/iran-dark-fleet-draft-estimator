# Shadow Fleet STS Draft Anomaly Detector

![STS Draft Anomaly Chart](sts_draft_anomaly.png)

### The Intelligence Problem
During illicit Ship-to-Ship (STS) oil transfers, shadow-fleet tankers frequently switch off their AIS transponders ("going dark") and leave their **AIS draft** unchanged—falsely reporting that the vessel is still empty (in ballast) after loading crude oil at sea.

### How This Model Catches It
* **Empty Tanker (Ballast):** Rides high above the waterline, casting a **longer shadow** on optical satellite imagery.
* **Loaded Tanker (Laden):** Sinks deeper into the water after an STS transfer, shortening the hull freeboard and casting a **significantly shorter shadow**.

This Python prototype compares manual **AIS-reported draft** against **satellite-estimated draft** across a vessel's voyage, flagging discrepancies greater than 3.0 meters following an AIS blackout window near Eastern Outer Port Limits (EoPL).

### Repository Files
* `estimate_draft_sts.py` — Compares AIS draft logs against satellite-estimated draft measurements and flags unrecorded cargo loading.
* `sts_draft_log.csv` — Sample voyage observation table showing a 7.7-meter draft discrepancy post-STS transfer.
* `sts_draft_anomaly.png` — Visual timeline of the AIS blackout and draft divergence.

*(Note: Observation values in this prototype are simulated to demonstrate maritime OSINT draft-verification methodology.)*
