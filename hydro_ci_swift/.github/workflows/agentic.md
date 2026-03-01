# HydroMorph iOS — Agentic Workflow
# GitHub Agentic Workflows (technical preview, Feb 2026)
# Compile with: gh aw compile

## CI Failure Analysis

When a workflow run fails:

1. Read the Xcode build logs from the failed step
2. Identify whether it's a Swift compiler error, missing framework, signing issue, or Xcode version mismatch
3. Comment on the commit with the exact error, the file/line if available, and a suggested fix

## PR Review — Pipeline Integrity

When a pull request modifies files in `HydroMorph/Models/MorphometricsPipeline.swift` or `HydroMorph/Utilities/`:

1. Verify clinical thresholds haven't been changed without justification:
   - Brain mask: HU [-5, 80]
   - CSF: HU [0, 22]
   - Evans Index cutoff: 0.3
   - Callosal angle cutoff: 90°
   - Volume cutoff: 50 mL
2. Check that voxel indexing uses column-major order: `x + y*X + z*X*Y`
3. Verify morphological ops use 6-connectivity (not 26)
4. Flag any threshold or algorithm changes as requiring clinical review

## Issue Triage

When a new issue is opened:

1. Classify as: `parser` (NIfTI/gzip), `pipeline` (segmentation/metrics), `ui` (SwiftUI views), or `build` (Xcode/signing)
2. Apply the appropriate label
3. Suggest which source file(s) are most relevant
