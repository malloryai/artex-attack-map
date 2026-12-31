# ARTEX attack map

[Open the interactive report](https://malloryai.github.io/artex-attack-map/)

Select a step to see its source, MITRE ATT&CK mapping and defensive checks. Arrows follow the sequence described by a source. Dashed lines connect observations with no established order.

## Procedure selection

**Publisher + AOF** starts with the global `artex` procedure search. It keeps a procedure when both conditions apply.

- The reference has `claim_origin=publisher` and an `attack_narrative` of `incident`, `sensor` or `limited`.
- The procedure links directly to ARTEX or another agentic offensive framework (AOF).

The reference labels describe the article as a whole. When every reference qualifies, only the framework link excludes procedures. The report identifies the simulated banking exercises separately. Check individual procedures for guidance or unverified claims. **All matches** includes the full text search, even when a procedure has no framework link.

## Downloads

- [ATT&CK Navigator layer](https://malloryai.github.io/artex-attack-map/ARTEX-Navigator.json)
- [Procedure review CSV](https://malloryai.github.io/artex-attack-map/ARTEX-procedures.csv)
- [Standalone HTML](https://raw.githubusercontent.com/malloryai/artex-attack-map/main/index.html)

These links use the default selection. For the complete dataset, select **All matches** in the report and use the download buttons. Use **Export rows** in Procedures for a filtered CSV. The matrix can export a Navigator layer for the selected mapping mode.

The CSV shows the reference labels, linked frameworks and mapping decisions. Compare `indexed_id` with `reviewed_id` to see the effect of the review. A blank reviewed ID indicates insufficient evidence for a technique. Navigator scores count groups of related references. They do not measure the number of intrusions.

To use the report offline, save `index.html` and open it in a browser. The report embeds the data and both downloads.

## Sources

The report links to the original publications and uses the [Enterprise ATT&CK catalog](https://attack.mitre.org/tactics/enterprise/). MITRE ATT&CK® is a registered trademark of The MITRE Corporation. The report includes the license for [Geist and Geist Mono](https://github.com/vercel/geist-font).
