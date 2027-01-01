---
name: zenith-dataset-validation
description: Design deterministic pre-training checks for Zenith datasets, including schema conformance, corruption, leakage, class balance, split separation, and reproducibility. Use when auditing, preparing, or reviewing a dataset before Zenith training.
---

# Zenith Dataset Validation

## Purpose

Establish whether a specific dataset snapshot is understood, structurally valid, internally consistent, and safely separated before anyone starts Zenith training. Produce a repeatable validation plan and a clear pass/fail/findings report; do not silently repair data or decide that an undocumented assumption is acceptable.

Training runs on the Zenith local environment. This skill only plans or performs dataset validation within the user's explicit authorization; it must not start training, incur training costs, or invoke an assumed training runner. Project Brainwave is an FPGA inference target for an already-trained model, not a training GPU. Never assume a Zenith runner, Brainwave service or endpoint, dataset format, credentials, or local paths exist. Request the needed configuration rather than inventing it.

## When to use

Use this skill when asked to:

- Validate or audit a dataset before training, compare a dataset revision, or assess whether a snapshot is reproducible.
- Check schema, malformed or corrupted records, duplicate/leaked examples, class balance, or train/validation/test separation.
- Define validation criteria or provide a dataset-readiness report for Zenith.

Do not treat a model's accuracy, a successful training run, or FPGA inference behavior as proof that the dataset is valid.

## Procedure

1. **Establish scope and authorization.** Identify the dataset snapshot and the requested action (design checks, inspect metadata, or inspect content). Confirm which files/splits may be read and whether any outputs may be written. Prefer read-only inspection. Do not modify, delete, move, normalize, relabel, or resplit source data without explicit authorization.
2. **Collect the contract before judging.** Obtain the declared schema or data dictionary, expected task and labels, split definitions, identifier and grouping semantics, any time boundary, known exclusions, and relevant acceptance thresholds. Ask for missing essentials. Do not infer a label map, schema, permitted nullability, or split policy from filenames or a small sample. If no formal contract exists, state that limitation and propose checks as provisional rather than claiming conformance.
3. **Identify a stable snapshot.** Record the supplied dataset identity/version and the inventory available for inspection. Note files, split membership, sizes or record counts where accessible, and the method used to identify the snapshot. Use stable ordering and explicit inclusion rules. Do not assume a directory layout or data format. If snapshot identity cannot be established, mark reproducibility as unverified.
4. **Validate schema and semantics.** Compare every relevant record or a clearly disclosed coverage against the declared contract. Check required and unexpected fields, types, nullability, allowed values, numeric bounds, label encoding, and cross-field constraints. Verify that identifiers and split assignments are present and interpretable where required. Report coverage and violations by field and split; distinguish a hard contract violation from a proposed quality warning.
5. **Check corruption and integrity.** Use only format-appropriate checks supported by the supplied data and available tools. Look for unreadable or truncated files/records, parse/decode failures, invalid encodings, inconsistent dimensions or structure when applicable, missing references, and integrity mismatches when trusted checksums are provided. Count examined, failed, and unexamined items. Do not invent a file type, decoder, checksum source, or automatic repair procedure.
6. **Check duplicates and leakage.** Look for exact duplicates and, only where meaningful and supported, near-duplicates. Compare records across splits and within splits. Check whether related examples sharing a person, entity, session, source, or other grouping key cross split boundaries; inspect time ordering or future-derived fields when the task has temporal structure. Check target-derived features and identifiers that could reveal labels. Use the contract to determine which relationships are leakage; otherwise report evidence and uncertainty without declaring a violation solely on intuition. Do not expose sensitive record contents in the report.
7. **Check class balance and label quality.** For classification tasks with a defined label set, report per-split counts and proportions, missing/unknown labels, and the relation between split distributions. Compare them with user-provided acceptance criteria. If no threshold is specified, report the observed distribution and flag potentially material imbalance for review; do not invent a universal pass threshold or rebalance the data.
8. **Verify split separation.** Confirm that declared train, validation, and test memberships are mutually exclusive at the required unit of separation (record, group, subject, source, or time period). Report overlap counts and the comparison key used. Check for missing or multiply assigned examples, and ensure the test set is not used as a tuning set if that governance rule is in scope. If split definitions or the required unit are unclear, ask rather than assume.
9. **Make the checks reproducible.** Record the exact snapshot identity, contract/version, inclusion and exclusion rules, check definitions, thresholds, comparison keys, coverage, and tool/version information when available. Use deterministic traversal and stable ordering. When authorized and supported, use trusted per-file hashes or a canonical manifest to identify content; disclose the hashing/canonicalization method and limitations. Do not claim bitwise reproducibility if file identity, metadata, or environment details are unavailable. Separate repeatable deterministic checks from subjective review.
10. **Report and hand off.** Provide a concise verdict (pass, fail, or inconclusive), scope and coverage, findings with severity and affected counts, unresolved assumptions, and the snapshot/contract identifiers needed to reproduce the result. State whether the next action is safe to consider; validation alone is not authorization to train. Give owners concrete remediation or clarification requests without changing source data. Hand schema disagreements to the dataset/schema owner, suspected corruption or provenance issues to the data engineering or data steward owner, leakage/split-policy questions to the data science or evaluation owner, and readiness decisions to the Zenith training owner. If Brainwave deployment is mentioned, hand inference-target compatibility to its responsible owner; do not treat it as a training destination.

## Expected validation outputs

For each check, report:

- **Status:** pass, fail, warning, or not assessed, with the reason.
- **Scope:** snapshot, split(s), records/files examined, and coverage or exclusions.
- **Evidence:** counts and concise descriptions, not sensitive raw records.
- **Criterion:** the contract rule or user-approved threshold; label provisional criteria explicitly.
- **Reproduction details:** stable snapshot identifier, contract version, check method, keys, and relevant tool/version information when known.

The overall verdict is **pass** only when the agreed hard requirements have been checked and satisfied. Use **fail** for a confirmed hard violation and **inconclusive** when essential contract, snapshot, access, or coverage is missing. Warnings do not become passes for unresolved hard requirements. Clearly separate validation findings from suggested remediation and from any training decision.

## Safety and operating limits

- Keep the work read-only unless the user explicitly authorizes a specific data change; preserve an original snapshot and report any authorized transformation separately.
- Minimize access to personal, confidential, or regulated data. Prefer counts and keyed findings over copying content; never place sensitive records or credentials in reports or logs.
- Do not upload dataset contents to external services, disclose them to other agents, or use them for unrelated analysis without explicit authorization and applicable safeguards.
- Do not silently drop bad records, deduplicate, relabel, rebalance, derive new splits, or change schemas. Present proposed changes for approval and keep them distinct from validation.
- Do not fabricate commands, APIs, runner behavior, hardware, endpoints, formats, credentials, paths, or acceptance thresholds. Ask for access/configuration and tool details when needed; otherwise provide a validation plan and mark execution unverified.
- Do not start Zenith training or incur compute/costs without an explicit request. Brainwave is for FPGA inference of an already-trained model, never a presumed training resource.
