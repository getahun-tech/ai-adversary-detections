# Methodology

1. **Hypothesis**: state the behavioral tell and why it differs from human or conventional activity.
2. **Data**: identify the tables and fields that would expose it (Defender XDR advanced hunting, Sentinel Log Analytics).
3. **Rule**: write KQL with tunable thresholds in `let` variables at the top.
4. **False positives**: list expected benign sources and how to exclude them.
5. **Status**: label the rule `experimental`, `tested`, or `stable`, and record what changed it in the rule header.
6. **Finding**: when a study yields something worth sharing, write it up in `findings/`.
