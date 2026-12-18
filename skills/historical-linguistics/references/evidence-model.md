# Evidence model for systematic comparison

Use a transparent tabular model for medium and large studies. Adapt to the project database rather than forcing these exact filenames. Current user data and primary sources govern the content.

## Data tables

**Attestations:** one record per attestation or independently meaningful variant.

```tsv
attestation_id	system_id	dialect	period	source_id	page_table_entry	original_form	normalized_form	original_gloss	usage_context	speaker_or_variant	source_dependency	transcription_notes
```

**Coverage/search ledger:** one row per surveyed concept or search slot and comparison pair, including negative and missing results.

```tsv
comparison_pair	concept_or_search_slot	system_a_coverage	system_b_coverage	all_a_root_ids	all_b_root_ids	candidate_ids	search_scope	result_status	reason	source_refs
```

Distinguish not surveyed, surveyed but one side unavailable, both sides available with no supported cognate candidate, and candidate found. Keep alternative forms and queries, including semantic-neighbor retrieval, without counting them as extra concepts in the denominator. Mere comparable glosses belong in coverage, not in positive cognate evidence.

**Root candidates:** one row per proposed alignment of morphemes, NOT per arbitrary match between glosses.

```tsv
candidate_id	etymon_group_id	system_a	system_b	a_attestation_ids	b_attestation_ids	a_full_form	b_full_form	a_compared_morpheme	b_compared_morpheme	alignment	a_onset	a_medial	a_nucleus	a_coda	a_nasality	a_tone_or_register	a_position	a_adjacent_context	b_onset	b_medial	b_nucleus	b_coda	b_nasality	b_tone_or_register	b_position	b_adjacent_context	morphology	semantic_path	alternative_roots	loan_evidence	data_quality	cognacy_grade	grade_reason	discovery_or_test	source_refs
```

For both systems separately preserve historical and modern feature values when testing conditioning. Keep raw and normalized data accessible; normalize only the specific comparison dimensions with documented mappings. Distinguish zero/absence of a segment from a missing reading, unclear segmentation and an unspecified reconstructed feature. Do not remove duplicate attestations from provenance, but group dependent roots for counting. An etymon_group_id can itself be provisional.

**Rule audit:** one row per candidate and hypothesis, with rules defined in a separate table.

```tsv
hypothesis_id	candidate_id	etymon_group_id	comparison_pair	eligible_historical_environment	observed_reflex	predicted_reflex	evidence_role	control_quality	cognacy_grade	earlier_contrast_evidence	alternative_etymon_evidence	comment	competing_analysis	next_test
```

Use roles: recurring correspondence, alternative correspondence series, distinct earlier input/conditioning, alternative etymon or false friend, separate lexical history, control-outside-environment, unexplained inherited reflex, ambiguous, ineligible, unavailable. Label the observed correspondence outcome independently of cognacy grade and its possible historical explanation. A row may have multiple competing explanations. Record evidence for the earlier contrast and alternative etyma separately; never assign either merely because the reflex differs. Grade controls as strict, partial or non-comparable with a reason (e.g., present-day rime agrees but reconstructed coda differs).

**Rule inventory:**

```tsv
hypothesis_id	system_a	system_b	correspondence	input_class	outcome_class	historical_environment	proposed_direction	lineage_and_stage	ordered_rules	lexical_stratum	source_basis	held_out_prediction	status	unresolved_or_alternative_outcomes
```

Use a directional formulation only if supported. Record changes in hypothesis status rather than silently changing the criteria. Grade candidate cognacy consistently within the study, for example:

- A: strong, independently grounded cognate candidate (compatible root/meaning/history and other independent comparative evidence).
- B: plausible but has some unresolved feature/semantic/root question.
- C: weak or exploratory pending explicit checks.
- X: rejected/non-evidential entry (including mechanical gloss hits with no additional evidence). Separate outright rejection from unavailable data.

Grades are not probabilities. Source-specific ratings may have different criteria; preserve original classifications and map them explicitly rather than equating letters. A high-grade candidate with a different reflex may reveal a previously unrecognized historical contrast; a low-grade candidate may be a different etymon or suggest a new search. Separately label data reliability (original checked, reliable transcription, secondary quotation, uncertain, etc.).

## Reproducible matrix and statistics

For each **fixed pair of coherent systems**, construct a distinct mapping table:
- rows: source onset/rime/tonal class (or a specified feature of it);
- columns: target class;
- cells: number of distinct independent etymon groups, linked to their records and graded separately;
- annotate matched environment, alternative destinations, uncertain/missing forms and controls.

Build complete rime (including medial, nucleus, coda, nasality) matrices before a more permissive nucleus-only matrix. Keep undefined codas/classes out of strict exact counts. Compare onset series under historical rime and prosody controls; compare rime series across onsets, and show constrained subsets. Keep historical tone separate from synchronically observed pitch.

For duplicated sources or related dialects, count independent etyma only, not source lines or daughter reflexes. Uncertain root identity warrants a sensitivity range rather than counting many copies as separate roots. For multiple proposed roots for one concept, avoid artificially inflating a concept-level numerator; root-level counts are a different statistic.

If ranking comparison groups, use all comparable concepts within each group, not just the intersection of every group or the set preselected as candidate cognates:
- Denominator: concepts with usable source and target data in the defined systems (or explicitly defined etymon slots for a different study). State whether ambiguous or partial data qualify; deduplicate consistently.
- Numerator: concepts with at least one strong candidate (and separately strong + plausible). Exclude purely mechanical gloss matches. Give n/N and grade definition. Unknown/missing coverage is a separate count. A measured proportion estimates this corpus-and-grading procedure's yield, not true fraction of cognates or genetic closeness.
- Count distinct repeated mappings with ≥2, ≥3, etc. independent roots; show actual roots, alternate destinations and cross-environment replication. These are descriptive thresholds, not a statistical significance criterion.
- Compare conditional coherence: for a given source class, give supporting independent roots / all eligible independently graded comparable roots for that source class in the proposed environment. Include alternative and unexplained outcomes; proportions describe the distribution, not a vote on whether a correspondence is valid. Report scope, sample size and exclusions. Do not count a divergent inherited reflex as "not comparable" merely because it differs. Distinguish a well-supported false friend from an uncertain candidate.
- To summarize overall coherence of identical source rimes, optionally compute pairs: if a source rime has n independently matched roots and target destination counts k_j, number of consistent pairs = sum_j choose(k_j,2); total pairs = choose(n,2). Sum within a single comparison system (or explicitly aggregate *separate* within-system descriptive statistics, not pool their inventories). Show raw counts, not just percentages. Frequency-skewed categories contribute more pairs, and pairs are not independent observations.
- If using a shuffled baseline, preserve marginal category frequencies within each system and clearly state that post-selected candidate pairs, non-independent etyma and uneven coverage preclude treating that as an inferential significance test unless properly controlled. Do not use a p-value or automated score to prove cognacy/subgrouping.
- Repeat with strong-only grades, full vs simplified segments, disputed roots excluded, uncertain historical classes excluded, discovery topics removed or held-out material added, and known loans excluded. Compare robustness; criterion-dependent rankings should be reported as such.

Pseudocode:
```
for pair in coherent_comparison_pairs:
    records = data.for_pair(pair)    # never union different proto systems as if one
    record_coverage(records)
    for hypothesis in hypotheses_for(pair):
        forward = all_records_meeting_source_input_and_environment(records)
        reverse = all_records_with_target_reflex(records)
        controls = matched_environment_and_near_class(records)
        audit = classify_cognacy_context_outcome(forward, reverse, controls)
        summarize_by_independent_etymon(audit)
        show_correspondence_series_and_competing_explanations(audit)
        test_predefined_predictions_on_new_data(hypothesis)
```

## Output useful to a linguist

Begin with the answer and its confidence, then show raw forms with source and reconstructed forms explicitly marked with *, not just category counts. Recommended compact table:

| Meaning / root ID | System A (stage) | System B (stage) | Full rime / onset / tone controls | Source | Cognacy grade | Role for this hypothesis |
|---|---|---|---|---|---|---|

Report the recurring series and alternative outcomes for each proposed law, their interpretation as potential earlier distinctions or competing etyma, other evidence-supported explanations, and discriminating follow-up comparisons. Discuss data absent from eligibility (without treating absence as negative evidence). If creating an HTML matrix, support filtering by pair, grade, phonological category, hypothesis and evidence role; keep all correspondence series and unexplained outcomes visible together by default. Also provide machine-readable TSV/CSV and precise source links or page/entry IDs when producing a reusable research artifact.

For updates, preserve prior reconstruction in a separate field and report: changed root or series; previous vs new value; underlying raw forms; evidence added; competing interpretation; residual uncertainty. Never alter the user's lexicon/publication/reconstruction files without a request to do so.
