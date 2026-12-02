# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 79 files · ~80,081 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 101 files seen (22%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1701 nodes · 4168 edges · 81 communities (54 shown, 27 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 323 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- _Gen
- Viewer HTTP API
- Viewer App Script
- generate
- RecordStore
- Entry
- llm_config.py
- json
- test_viewer.py
- linker.py
- test_raw_text.py
- RawRecord
- plot_element
- generator.py
- Settings
- test_types.py
- normalise
- json
- test_audit.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- RecordTools
- StoredEntry
- toy.py
- test_model.py
- matcher.py
- plan.py
- orchestra_cli.py
- Viewer Navigation
- variant_forms
- test_people.py
- .get
- agent.py
- test_replace.py
- tools.py
- ModelBrain
- Span
- handle_api
- anonymizer.py
- store.py
- test_anonymizer.py
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- Normalised
- agent_report
- anonymizer/tests/conftest.py
- typing
- particle_forms
- _is_initials
- _is_short
- test_matcher.py
- server.py
- json
- test_wordlists.py
- .__str__
- .trace
- Viewer Entry Rendering
- sample
- normalise.py

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 66 edges
3. `ShiftList` - 47 edges
4. `Person` - 38 edges
5. `Span` - 35 edges
6. `_Gen` - 34 edges
7. `YamlPeopleDirectory` - 34 edges
8. `variants()` - 34 edges
9. `normalise()` - 32 edges
10. `person_variants()` - 30 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `test_model_brain_citations_are_checked()` --uses--> `ModelBrain`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/agent.py
- `test_model_brain_speaks_the_tool_calling_protocol()` --uses--> `ModelBrain`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/agent.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (81 total, 27 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (63): ShiftFileError, ShiftList, _yaml_files(), shifts(), crew(), example(), folders(), handover() (+55 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (31): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+23 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.11
Nodes (14): preset(), generate(), SizeBudgetError, end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+6 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (4): RecordStore, scope(), meta(), profiles()

### Community 6 - "Entry"
Cohesion: 0.19
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 7 - "llm_config.py"
Cohesion: 0.15
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 8 - "json"
Cohesion: 0.13
Nodes (15): load_records(), main(), run(), _files(), people(), test_a_sampled_record_without_marks_stops_scoring(), test_a_second_run_needs_force(), test_main_prints_the_report() (+7 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "test_raw_text.py"
Cohesion: 0.06
Nodes (28): check_example(), _entries(), _form(), _iso(), _mention(), _people(), _Person, raw_records() (+20 more)

### Community 12 - "RawRecord"
Cohesion: 0.07
Nodes (9): Anonymizer, test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.09
Nodes (12): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+4 more)

### Community 15 - "generator.py"
Cohesion: 0.18
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "Settings"
Cohesion: 0.18
Nodes (11): test_confidence_learns_from_reviews_and_evidence(), learned_counts(), score(), Settings, verdict(), candidates(), incident_parts(), incident_symptoms() (+3 more)

### Community 17 - "test_types.py"
Cohesion: 0.09
Nodes (25): test_find_takes_the_rewritten_text_and_the_hints(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+17 more)

### Community 18 - "normalise"
Cohesion: 0.19
Nodes (13): normalise(), _words(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_fold_nfkc_casefold_strip_accents(), test_half_width_katakana_matches_the_full_width_name() (+5 more)

### Community 19 - "json"
Cohesion: 0.19
Nodes (9): _entry(), export(), _key(), Traced, test_export_goes_only_into_a_folder_named_audit(), test_export_is_readable_by_its_owner_only(), test_export_never_overwrites_a_sample(), test_export_writes_one_line_per_record() (+1 more)

### Community 20 - "test_audit.py"
Cohesion: 0.26
Nodes (12): score(), reviewed(), test_a_mark_missing_from_the_raw_text_stops_scoring_without_showing_it(), test_a_partly_covered_occurrence_is_missed(), test_a_wrong_replacement_matching_no_span_stops_scoring(), test_an_occurrence_split_over_two_spans_counts_as_covered(), test_export_then_hand_marks_then_score(), test_marks_match_whole_words_only() (+4 more)

### Community 21 - "test_variants.py"
Cohesion: 0.10
Nodes (37): Person, _directory_spellings(), person_variants(), by_form(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name() (+29 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.06
Nodes (19): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, PeopleFileError, _person(), _read_directory() (+11 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 31 - "toy.py"
Cohesion: 0.14
Nodes (12): _covered(), _occurrences(), _anonymizer(), apply_marks(), _check_example(), _marks(), Pass1Report, report() (+4 more)

### Community 32 - "test_model.py"
Cohesion: 0.06
Nodes (30): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), Pass2Unavailable, run_pass2(), SpanModel, StubModel (+22 more)

### Community 33 - "matcher.py"
Cohesion: 0.11
Nodes (15): _covers(), _email(), _fuzzy(), _limit(), _merge(), _outside(), _overlap(), possessive() (+7 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.07
Nodes (20): ControlArchive, _as_of(), _ask(), _demo(), _export_static(), _info(), main(), _open() (+12 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variant_forms"
Cohesion: 0.14
Nodes (9): family_parts(), variant_forms(), _given_forms(), _given_initials(), _initial_forms(), test_family_parts(), test_text_written_with_ue_matches_a_variant_of_the_directory_name(), test_variant_forms() (+1 more)

### Community 38 - "test_people.py"
Cohesion: 0.08
Nodes (32): YamlPeopleDirectory, example(), _ListDirectory, merged(), test_a_class_missing_a_method_is_not_a_directory(), test_any_class_with_get_ids_refresh_is_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line() (+24 more)

### Community 39 - ".get"
Cohesion: 0.15
Nodes (17): test_loads_the_example_directory(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_unknown_id_raises_key_error(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people(), common_forms() (+9 more)

### Community 40 - "agent.py"
Cohesion: 0.24
Nodes (7): test_check_rejects_a_citation_no_tool_returned(), Brain, check(), Citation, diagnose(), Proposal, Trigger

### Community 41 - "test_replace.py"
Cohesion: 0.11
Nodes (31): author_role(), pass2(), rewrite_fields(), alone(), model_span(), run(), test_a_capitalised_common_word_used_as_a_product_name_is_replaced(), test_a_common_word_author_is_still_the_person() (+23 more)

### Community 44 - "Span"
Cohesion: 0.25
Nodes (6): Span, FindsMark, test_a_class_with_find_is_a_span_model(), test_model_spans_are_returned_as_a_tuple(), test_spans_index_the_text_the_model_read(), test_span_fields_in_q8_order()

### Community 45 - "handle_api"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "anonymizer.py"
Cohesion: 0.09
Nodes (11): _edit(), _merged(), pass1(), pass1_edits(), _rewrite(), _shift(), strip_author(), Pass1Result (+3 more)

### Community 47 - "store.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 48 - "test_anonymizer.py"
Cohesion: 0.10
Nodes (29): Pass1Anonymizer, anon(), BrokenModel, builds(), directory(), FakeModel, record(), test_a_hint_pass2_covers_is_resolved() (+21 more)

### Community 49 - "pytest"
Cohesion: 0.11
Nodes (12): test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), test_person_is_frozen_and_hashable(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened() (+4 more)

### Community 50 - "test_agent.py"
Cohesion: 0.12
Nodes (15): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+7 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "typing"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 64 - "test_matcher.py"
Cohesion: 0.06
Nodes (66): match(), Matches, _position(), role_token(), variants(), directory(), found(), mark_on_shift() (+58 more)

### Community 67 - "server.py"
Cohesion: 0.19
Nodes (7): package_dir(), source_path(), make_handler(), do_GET(), do_POST(), _send(), source_page()

### Community 68 - "json"
Cohesion: 0.24
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 69 - "test_wordlists.py"
Cohesion: 0.14
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 74 - ".trace"
Cohesion: 0.10
Nodes (8): _Counts, _union(), Anonymized, to_original(), test_to_original_maps_around_and_over_tokens(), back(), Summarizer, Summary

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 76 - "sample"
Cohesion: 0.18
Nodes (12): _quotas(), sample(), ids(), population(), test_a_sample_larger_than_the_population_takes_everything(), test_another_seed_gives_another_sample(), test_n_must_not_be_negative(), test_records_with_unresolved_hints_are_added_up_to_the_cap() (+4 more)

### Community 84 - "normalise.py"
Cohesion: 0.17
Nodes (7): _exact(), _wordy(), _clusters(), _combines(), _fold(), _is_accent(), test_folding_by_character_equals_folding_the_whole_name()

## Knowledge Gaps
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `json`, `agent.py`, `linker.py`, `tools.py`, `plot_element`, `As-of Calendar Reads`, `store.py`, `generator.py`, `pytest`, `test_agent.py`, `Settings`, `precedents.py`, `agent_report`, `StoredEntry`?**
  _High betweenness centrality (0.097) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06282847587195413 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `_Gen` to `.review_precedents`, `plan.py`, `generate`, `generator.py`, `.finish_planted`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._
- **Are the 36 inferred relationships involving `ShiftList` (e.g. with `_anonymizer()` and `shifts()`) actually correct?**
  _`ShiftList` has 36 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `generate()` connect `generate` to `_Gen`, `plan.py`, `orchestra_cli.py`, `json`, `test_viewer.py`, `plot_element`, `generator.py`, `pytest`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._