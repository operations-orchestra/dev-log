# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 79 files · ~77,990 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 101 files seen (22%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1646 nodes · 4037 edges · 86 communities (61 shown, 25 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 316 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- .propose
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- Entry
- QueryLog
- confidence.py
- test_viewer.py
- linker.py
- raw_text.py
- RawRecord
- plot_element
- generator.py
- RecordTools
- test_types.py
- normalise
- audit.py
- test_audit.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- generate
- StoredEntry
- toy.py
- test_model.py
- matcher.py
- plan.py
- orchestra_cli.py
- Viewer Navigation
- variants.py
- test_people.py
- .get
- variants
- test_replace.py
- json
- test_matcher.py
- YamlPeopleDirectory
- handle_api
- Span
- store.py
- test_anonymizer.py
- pytest
- ModelBrain
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- run_pass2
- .trace
- anonymizer/tests/conftest.py
- typing
- test_boundaries.py
- test_conftest.py
- As-of Store Tests
- test_agent.py
- match
- _ListDirectory
- people.py
- server.py
- json
- test_wordlists.py
- .create
- anonymizer/model.py
- anonymizer/__init__.py
- Viewer Entry Rendering
- _exact
- make_handler
- Normalised
- mark_on_shift

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 66 edges
3. `Person` - 39 edges
4. `Span` - 35 edges
5. `YamlPeopleDirectory` - 34 edges
6. `_Gen` - 34 edges
7. `variants()` - 33 edges
8. `normalise()` - 32 edges
9. `person_variants()` - 30 edges
10. `ShiftList` - 29 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `raw_records()` --calls--> `from_iso()`  [INFERRED]
  example-device/example_device/raw_text.py → utils/utils/timeutil.py
- `_info()` --calls--> `info()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `_show()` --calls--> `show_incident()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py
- `_plot()` --calls--> `plot_element()`  [INFERRED]
  example-device/orchestra_cli.py → aggregator/aggregator/view.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (86 total, 25 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - ".propose"
Cohesion: 0.36
Nodes (5): test_confidence_learns_from_reviews_and_evidence(), ScriptedBrain, score(), Settings, verdict()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (32): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+24 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "Synthetic Event Generator"
Cohesion: 0.17
Nodes (3): _Gen, Fault, Run

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (4): RecordStore, scope(), meta(), profiles()

### Community 6 - "Entry"
Cohesion: 0.19
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 7 - "QueryLog"
Cohesion: 0.17
Nodes (6): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, Proposal, Call, QueryLog

### Community 8 - "confidence.py"
Cohesion: 0.22
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "raw_text.py"
Cohesion: 0.15
Nodes (10): check_example(), _entries(), _form(), _iso(), _mention(), _people(), _Person, raw_records() (+2 more)

### Community 12 - "RawRecord"
Cohesion: 0.09
Nodes (7): CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (12): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+4 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "RecordTools"
Cohesion: 0.12
Nodes (6): test_the_agent_sees_nothing_after_the_moment(), Brain, diagnose(), Trigger, RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (25): Pass1Result, test_find_takes_the_rewritten_text_and_the_hints(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 19 - "audit.py"
Cohesion: 0.18
Nodes (15): _entry(), _key(), _quotas(), sample(), Traced, ids(), population(), test_a_sample_larger_than_the_population_takes_everything() (+7 more)

### Community 20 - "test_audit.py"
Cohesion: 0.15
Nodes (19): AuditScore, export(), score(), reviewed(), test_a_mark_missing_from_the_raw_text_stops_scoring_without_showing_it(), test_a_partly_covered_occurrence_is_missed(), test_a_wrong_replacement_matching_no_span_stops_scoring(), test_an_occurrence_split_over_two_spans_counts_as_covered() (+11 more)

### Community 21 - "test_variants.py"
Cohesion: 0.13
Nodes (29): Person, forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_aliases(), test_both_name_orders(), test_compound_family_parts_are_fuzzy() (+21 more)

### Community 22 - "precedents.py"
Cohesion: 0.16
Nodes (9): agent_report(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.10
Nodes (12): PeopleDirectory, _epoch(), _fields(), _list(), _local_time(), Posting, _posting(), _read_shift() (+4 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "generate"
Cohesion: 0.13
Nodes (13): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+5 more)

### Community 31 - "toy.py"
Cohesion: 0.09
Nodes (22): _covered(), _occurrences(), _anonymizer(), apply_marks(), _check_example(), load_records(), main(), _marks() (+14 more)

### Community 32 - "test_model.py"
Cohesion: 0.10
Nodes (21): check_endpoint(), EndpointRefused, StubModel, FindsMark, span_model(), test_a_class_with_find_is_a_span_model(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains() (+13 more)

### Community 33 - "matcher.py"
Cohesion: 0.11
Nodes (16): _covers(), _email(), _fuzzy(), _limit(), _merge(), _outside(), _overlap(), possessive() (+8 more)

### Community 34 - "plan.py"
Cohesion: 0.23
Nodes (8): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan

### Community 35 - "orchestra_cli.py"
Cohesion: 0.05
Nodes (29): ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main() (+21 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.09
Nodes (18): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), particle_forms(), variant_forms(), _directory_spellings() (+10 more)

### Community 38 - "test_people.py"
Cohesion: 0.12
Nodes (18): example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_example_addresses_are_on_reserved_domains(), test_examples_are_documented_in_the_fixtures_readme(), test_examples_are_not_git_ignored() (+10 more)

### Community 39 - ".get"
Cohesion: 0.13
Nodes (20): on_shift(), test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_a_shared_name_author_gets_the_shared_roles(), test_the_example_lists_only_synthetic_people(), by_form(), common_forms() (+12 more)

### Community 40 - "variants"
Cohesion: 0.15
Nodes (15): variants(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_fuzzy_hit_on_a_common_word_is_a_hint(), test_a_fuzzy_hit_on_a_name_that_is_itself_a_word_is_a_hint(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint(), test_a_shared_name_next_to_one_persons_name_merges_to_that_person() (+7 more)

### Community 41 - "test_replace.py"
Cohesion: 0.13
Nodes (26): author_role(), pass2(), rewrite_fields(), directory(), model_span(), on_shift(), run(), test_a_common_word_author_is_still_the_person() (+18 more)

### Community 42 - "json"
Cohesion: 0.14
Nodes (17): toy_set(), write_raw(), _marks(), _names(), people_files(), raw(), test_authors_and_names_come_from_the_people_file(), test_every_mark_occurs_as_a_whole_word_in_the_raw_text() (+9 more)

### Community 43 - "test_matcher.py"
Cohesion: 0.10
Nodes (29): role_token(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word(), test_a_short_name_inside_a_full_name_is_not_matched_twice(), test_adjacent_hits_of_one_person_merge(), test_an_opening_bracket_mid_sentence_is_not_a_sentence_start() (+21 more)

### Community 44 - "YamlPeopleDirectory"
Cohesion: 0.21
Nodes (14): PeopleFileError, YamlPeopleDirectory, test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional(), test_empty_directory_stops_start_up(), test_empty_overlay_is_allowed(), test_failed_refresh_keeps_the_old_snapshot(), test_invalid_yaml_names_file_and_line() (+6 more)

### Community 45 - "handle_api"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "Span"
Cohesion: 0.13
Nodes (11): Matches, _edit(), _merged(), pass1(), pass1_edits(), _rewrite(), _shift(), strip_author() (+3 more)

### Community 47 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 48 - "test_anonymizer.py"
Cohesion: 0.11
Nodes (26): Pass1Anonymizer, anon(), BrokenModel, builds(), directory(), FakeModel, record(), shifts() (+18 more)

### Community 49 - "pytest"
Cohesion: 0.30
Nodes (8): _entry(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only(), test_unknown_element_is_rejected()

### Community 50 - "ModelBrain"
Cohesion: 0.15
Nodes (6): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), ModelBrain

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "run_pass2"
Cohesion: 0.10
Nodes (11): Pass2Unavailable, run_pass2(), SpanModel, Fails, Returns, test_a_class_without_find_is_not_a_span_model(), test_a_failing_model_raises_pass2_unavailable(), test_output_that_breaks_the_contract_raises_pass2_unavailable() (+3 more)

### Community 57 - ".trace"
Cohesion: 0.19
Nodes (5): _Counts, _union(), to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "typing"
Cohesion: 0.07
Nodes (4): status_changes(), StatusRule, write_archive(), safe()

### Community 60 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 63 - "test_agent.py"
Cohesion: 0.24
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 64 - "match"
Cohesion: 0.13
Nodes (16): match(), _position(), found(), test_a_known_address_is_an_email_span_of_its_owner(), test_an_address_is_compared_folded(), test_an_alias_in_another_script(), test_an_exact_spelling_is_not_reported_as_fuzzy(), test_any_other_address_is_an_email_span_with_no_owner() (+8 more)

### Community 66 - "people.py"
Cohesion: 0.24
Nodes (6): _apply_overlay(), _build(), _File, _names(), _person(), _read_directory()

### Community 67 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 68 - "json"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 69 - "test_wordlists.py"
Cohesion: 0.14
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 74 - "anonymizer/__init__.py"
Cohesion: 0.10
Nodes (4): Anonymized, Anonymizer, Summarizer, Summary

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 78 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **25 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `.create`, `QueryLog`, `confidence.py`, `linker.py`, `plot_element`, `As-of Calendar Reads`, `store.py`, `generator.py`, `RecordTools`, `precedents.py`, `typing`, `generate`, `StoredEntry`?**
  _High betweenness centrality (0.104) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09195402298850575 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `plan.py`, `generate`, `generator.py`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08705882352941176 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generate` to `plan.py`, `orchestra_cli.py`, `Synthetic Event Generator`, `.create`, `test_viewer.py`, `json`, `plot_element`, `generator.py`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._
- **Should `Viewer App Script` be split into smaller, more focused modules?**
  _Cohesion score 0.05855855855855856 - nodes in this community are weakly interconnected._