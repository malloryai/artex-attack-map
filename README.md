# ARTEX attack map

[Open the interactive report](https://malloryai.github.io/artex-attack-map/)

Explore reported activity involving ARTEX. Select a step to inspect its source, the MITRE ATT&CK mapping and the defensive checks. Arrows follow the sequence described by a source. Dashed lines connect observations that have no established order.

## Downloads

- [ATT&CK Navigator layer](https://malloryai.github.io/artex-attack-map/ARTEX-Navigator.json)
- [Procedure review CSV](https://malloryai.github.io/artex-attack-map/ARTEX-procedures.csv)
- [Standalone HTML](https://raw.githubusercontent.com/malloryai/artex-attack-map/main/index.html)

The matrix separates Mallory’s original labels from the analyst review. The CSV preserves both in `indexed_id` and `reviewed_id`. A blank reviewed ID indicates insufficient evidence for a technique. Navigator scores count groups of related references. They do not measure the number of intrusions.

To use the report offline, save `index.html` and open it in a browser. The report embeds the data and both downloads.

## Sources

The report links to the original publications and uses the [Enterprise ATT&CK catalog](https://attack.mitre.org/tactics/enterprise/). MITRE ATT&CK® is a registered trademark of The MITRE Corporation. The report includes the license for [Geist and Geist Mono](https://github.com/vercel/geist-font).
