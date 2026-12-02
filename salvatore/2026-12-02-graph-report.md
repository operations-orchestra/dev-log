# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 71 files · ~69,973 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 93 files seen (24%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1443 nodes · 3442 edges · 76 communities (53 shown, 23 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 299 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- diagnose
- Viewer HTTP API
- Viewer App Script
- Synthetic Event Generator
- RecordStore
- Entry
- QueryLog
- confidence.py
- test_viewer.py
- linker.py
- LLM Profile Config
- RawRecord
- plot_element
- generator.py
- RecordTools
- test_types.py
- normalise
- test_matcher.py
- _fake_model
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- generate
- StoredEntry
- test_model.py
- matcher.py
- plan.py
- orchestra_cli.py
- Viewer Navigation
- person_variants
- test_people.py
- .get
- Anonymized
- test_replace.py
- control_archive.py
- match
- test_wordlists.py
- server.py
- replace.py
- normalise.py
- variants
- pytest
- agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- YamlPeopleDirectory
- mark_on_shift
- anonymizer/tests/conftest.py
- readings.py
- test_boundaries.py
- test_conftest.py
- As-of Store Tests
- test_agent.py
- _ListDirectory
- test_view.py
- json
- possessive
- Viewer Entry Rendering

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 64 edges
3. `Person` - 39 edges
4. `_Gen` - 34 edges
5. `normalise()` - 32 edges
6. `variants()` - 31 edges
7. `YamlPeopleDirectory` - 30 edges
8. `Span` - 30 edges
9. `person_variants()` - 30 edges
10. `generate()` - 29 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `_brain()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py
- `_demo()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py
- `run()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/agent.py
- `agent()` --uses--> `ScriptedBrain`  [INFERRED]
  example-device/viewer/api.py → orchestrator/orchestrator/agent.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (76 total, 23 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.09
Nodes (39): ShiftFileError, ShiftList, crew(), example(), handover(), one(), people(), shift() (+31 more)

### Community 1 - "diagnose"
Cohesion: 0.15
Nodes (11): test_confidence_learns_from_reviews_and_evidence(), test_model_brain_citations_are_checked(), agent_report(), Brain, diagnose(), ScriptedBrain, Trigger, trigger_for() (+3 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (3): RecordStore, scope(), meta()

### Community 6 - "Entry"
Cohesion: 0.15
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 8 - "confidence.py"
Cohesion: 0.26
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "LLM Profile Config"
Cohesion: 0.12
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 12 - "RawRecord"
Cohesion: 0.09
Nodes (7): CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.11
Nodes (8): IncidentView, describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick()

### Community 15 - "generator.py"
Cohesion: 0.13
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (25): Pass1Result, Span, test_person_fields_in_plan_order(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 19 - "test_matcher.py"
Cohesion: 0.16
Nodes (19): role_token(), found(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word(), test_an_alias_in_another_script(), test_an_opening_bracket_mid_sentence_is_not_a_sentence_start() (+11 more)

### Community 20 - "_fake_model"
Cohesion: 0.25
Nodes (4): seen(), _fake_model(), do_POST(), test_model_brain_speaks_the_tool_calling_protocol()

### Community 21 - "test_variants.py"
Cohesion: 0.09
Nodes (42): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), by_form(), common_forms(), forms(), fuzzy_forms(), short_forms() (+34 more)

### Community 22 - "precedents.py"
Cohesion: 0.25
Nodes (7): precedents(), ask_time(), at_moment(), compare(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.06
Nodes (18): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, _person(), _read_directory(), _epoch() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "generate"
Cohesion: 0.12
Nodes (13): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+5 more)

### Community 30 - "StoredEntry"
Cohesion: 0.09
Nodes (4): _entry(), LinkView, PartRef, StoredEntry

### Community 32 - "test_model.py"
Cohesion: 0.05
Nodes (36): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), Pass2Unavailable, run_pass2(), SpanModel, StubModel (+28 more)

### Community 33 - "matcher.py"
Cohesion: 0.09
Nodes (17): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), _outside(), _overlap() (+9 more)

### Community 34 - "plan.py"
Cohesion: 0.18
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.07
Nodes (24): show_incident(), ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info() (+16 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "person_variants"
Cohesion: 0.11
Nodes (15): family_parts(), particle_forms(), variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials() (+7 more)

### Community 38 - "test_people.py"
Cohesion: 0.21
Nodes (16): PeopleFileError, test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_empty_directory_stops_start_up(), test_empty_overlay_is_allowed(), test_example_addresses_are_on_reserved_domains() (+8 more)

### Community 39 - ".get"
Cohesion: 0.15
Nodes (13): test_emails_and_logins_are_optional(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_unknown_id_raises_key_error(), test_without_overlay_the_overlay_fields_are_empty() (+5 more)

### Community 40 - "Anonymized"
Cohesion: 0.13
Nodes (4): Anonymized, Anonymizer, Summarizer, Summary

### Community 41 - "test_replace.py"
Cohesion: 0.14
Nodes (25): author_role(), pass2(), rewrite_fields(), model_span(), run(), test_a_common_word_author_is_still_the_person(), test_a_pass2_span_linked_to_someone_on_shift_gets_their_role(), test_a_pass2_span_that_does_not_fit_the_text_is_refused() (+17 more)

### Community 43 - "match"
Cohesion: 0.10
Nodes (23): match(), test_a_known_address_is_an_email_span_of_its_owner(), test_a_short_name_inside_a_full_name_is_not_matched_twice(), test_adjacent_hits_of_one_person_merge(), test_an_address_is_compared_folded(), test_an_exact_spelling_is_not_reported_as_fuzzy(), test_any_other_address_is_an_email_span_with_no_owner(), test_hints_never_overlap_a_replaced_span() (+15 more)

### Community 44 - "test_wordlists.py"
Cohesion: 0.15
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 45 - "server.py"
Cohesion: 0.12
Nodes (12): package_dir(), source_path(), Current, find_records(), make_handler(), do_GET(), do_POST(), _send() (+4 more)

### Community 46 - "replace.py"
Cohesion: 0.15
Nodes (9): Matches, _edit(), _merged(), pass1(), _rewrite(), _shift(), strip_author(), test_offsets_after_several_replacements_of_different_lengths() (+1 more)

### Community 47 - "normalise.py"
Cohesion: 0.19
Nodes (5): _clusters(), _combines(), _fold(), _is_accent(), Normalised

### Community 48 - "variants"
Cohesion: 0.16
Nodes (17): variants(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_fuzzy_hit_on_a_common_word_is_a_hint(), test_a_fuzzy_hit_on_a_name_that_is_itself_a_word_is_a_hint(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint(), test_a_shared_name_next_to_one_persons_name_merges_to_that_person() (+9 more)

### Community 49 - "pytest"
Cohesion: 0.21
Nodes (10): test_person_is_frozen_and_hashable(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once() (+2 more)

### Community 50 - "agent.py"
Cohesion: 0.23
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "YamlPeopleDirectory"
Cohesion: 0.24
Nodes (7): YamlPeopleDirectory, example(), merged(), test_failed_refresh_keeps_the_old_snapshot(), test_missing_file_is_an_error(), test_refresh_rereads_the_file(), test_refresh_rereads_the_overlay()

### Community 57 - "mark_on_shift"
Cohesion: 0.40
Nodes (3): directory(), mark_on_shift(), on_shift()

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 63 - "test_agent.py"
Cohesion: 0.22
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 66 - "test_view.py"
Cohesion: 0.33
Nodes (3): test_info_lists_incidents(), test_plot_writes_a_png(), test_show_incident_respects_as_of()

### Community 68 - "json"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **23 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `.entries`, `diagnose`, `Viewer HTTP API`, `Path`, `orchestra_cli.py`, `QueryLog`, `confidence.py`, `linker.py`, `LLM Profile Config`, `plot_element`, `As-of Calendar Reads`, `generator.py`, `pytest`, `precedents.py`, `generate`, `StoredEntry`?**
  _High betweenness centrality (0.121) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.09195402298850575 - nodes in this community are weakly interconnected._
- **Why does `handle_api()` connect `json` to `Viewer HTTP API`, `orchestra_cli.py`, `test_viewer.py`, `server.py`, `DqmArchive`, `generate`, `test_agent.py`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `_Gen` (e.g. with `DeviceConfig` and `DeviceModel`) actually correct?**
  _`_Gen` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `Synthetic Event Generator` to `plan.py`, `.finish_planted`, `.review_precedents`, `generator.py`, `generate`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._