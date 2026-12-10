# When a count answer adds information beyond five captions

Across 74 high-context COCO pairs the generic caption reader produced 53 correct strict ranks and 21 ties. Substituting an external Visual Genome count answer raised joint accuracy with a region-assisted visual reader by 11.5 points. On a separate aligned-context test only two of 49 pairs tied. Asking for the count on ties reached 99.0% individual accuracy versus 100% for the available regional fallback. On an availability-blind adverse panel only five of 48 pairs already had both count answers. A sharp missing-answer bound and an exact decision-changing completion quantify what the existing reports can establish.

[Central comparison](files/scene-count/report.md) · [Sharp certificate and skeptic's control](files/scene-count/proof.md) · [Input attribution and reconstruction](files/scene-count/source.md) · [Self-check](files/self-check.md)

Run `sh files/scene-count/run.sh` to reproduce the held tests, width and sensitivity bounds, and the Lean declarations.
