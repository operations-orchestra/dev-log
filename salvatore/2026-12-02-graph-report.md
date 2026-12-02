# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 81 files · ~81,761 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 103 files seen (21%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1745 nodes · 4304 edges · 87 communities (57 shown, 30 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 341 edges (avg confidence: 0.89)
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
- test_phones.py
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
- dataclasses
- test_model.py
- matcher.py
- plan.py
- orchestra_cli.py
- Viewer Navigation
- variants.py
- test_people.py
- .get
- diagnose
- test_replace.py
- ModelBrain
- match
- Span
- handle_api
- replace.py
- store.py
- test_anonymizer.py
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- variants
- ControlArchive
- anonymizer/tests/conftest.py
- typing
- pytest
- test_boundaries.py
- summarizer/__init__.py
- test_matcher.py
- server.py
- json
- test_wordlists.py
- .audit
- possessive
- handle_api
- _allowlist
- .trace
- Viewer Entry Rendering
- _ListDirectory
- fixture
- to_iso

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 71 edges
3. `Span` - 51 edges
4. `ShiftList` - 48 edges
5. `Person` - 40 edges
6. `YamlPeopleDirectory` - 36 edges
7. `variants()` - 36 edges
8. `_Gen` - 34 edges
9. `normalise()` - 32 edges
10. `person_variants()` - 30 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `test_confidence_learns_from_reviews_and_evidence()` --uses--> `Settings`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/confidence.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (87 total, 30 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (63): ShiftFileError, ShiftList, _yaml_files(), shifts(), crew(), example(), folders(), handover() (+55 more)

### Community 2 - "Viewer HTTP API"
Cohesion: 0.08
Nodes (32): agent(), agent_report(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted() (+24 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.12
Nodes (13): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+5 more)

### Community 6 - "Entry"
Cohesion: 0.13
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 7 - "llm_config.py"
Cohesion: 0.13
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 8 - "json"
Cohesion: 0.09
Nodes (22): _anonymizer(), _check_example(), load_records(), main(), Pass1Report, report(), run(), _files() (+14 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "test_raw_text.py"
Cohesion: 0.06
Nodes (27): check_example(), _entries(), _form(), _iso(), _mention(), _people(), _Person, raw_records() (+19 more)

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (9): strip_author(), test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.09
Nodes (10): info(), marks_detector(), plot_element(), bar(), dt(), tick(), scope(), test_info_lists_incidents() (+2 more)

### Community 15 - "generator.py"
Cohesion: 0.13
Nodes (15): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model() (+7 more)

### Community 16 - "Settings"
Cohesion: 0.19
Nodes (9): test_confidence_learns_from_reviews_and_evidence(), learned_counts(), score(), verdict(), candidates(), incident_parts(), incident_symptoms(), kinds_of() (+1 more)

### Community 17 - "test_types.py"
Cohesion: 0.13
Nodes (21): Pass1Result, test_pass2_writes_phone_as_a_token(), _call_kwargs(), _span(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens(), test_example_output_keeps_no_address(), test_pass1_hints_index_the_rewritten_text() (+13 more)

### Community 18 - "normalise"
Cohesion: 0.14
Nodes (18): normalise(), Normalised, test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents() (+10 more)

### Community 19 - "test_phones.py"
Cohesion: 0.12
Nodes (23): phone_pattern(), PhoneModel, phones(), record(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span(), test_a_phone_number_inside_fields() (+15 more)

### Community 20 - "test_audit.py"
Cohesion: 0.07
Nodes (34): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+26 more)

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (32): Person, by_form(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_a_form_in_a_script_without_case_is_not_short(), test_aliases() (+24 more)

### Community 22 - "precedents.py"
Cohesion: 0.19
Nodes (9): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.07
Nodes (19): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, PeopleFileError, _person(), _read_directory() (+11 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.17
Nodes (4): test_the_agent_sees_nothing_after_the_moment(), ScriptedBrain, RecordTools, ToolResult

### Community 31 - "dataclasses"
Cohesion: 0.07
Nodes (8): _covered(), _occurrences(), Anonymized, apply_marks(), _marks(), _wrong(), test_span_fields_in_q8_order(), safe()

### Community 32 - "test_model.py"
Cohesion: 0.08
Nodes (17): Fails, FindsMark, Returns, test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model(), test_a_failing_model_raises_pass2_unavailable(), test_find_takes_the_rewritten_text_and_the_hints(), test_host_names_are_compared_without_case_or_trailing_dot() (+9 more)

### Community 33 - "matcher.py"
Cohesion: 0.09
Nodes (16): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), _outside(), _overlap() (+8 more)

### Community 35 - "orchestra_cli.py"
Cohesion: 0.20
Nodes (16): _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main(), _open() (+8 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.09
Nodes (18): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), particle_forms(), variant_forms(), _directory_spellings() (+10 more)

### Community 38 - "test_people.py"
Cohesion: 0.12
Nodes (26): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+18 more)

### Community 39 - ".get"
Cohesion: 0.11
Nodes (22): on_shift(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_unknown_id_raises_key_error(), test_without_overlay_the_overlay_fields_are_empty() (+14 more)

### Community 40 - "diagnose"
Cohesion: 0.33
Nodes (4): Brain, diagnose(), Trigger, Settings

### Community 41 - "test_replace.py"
Cohesion: 0.11
Nodes (31): author_role(), pass2(), rewrite_fields(), alone(), model_span(), run(), test_a_capitalised_common_word_used_as_a_product_name_is_replaced(), test_a_common_word_author_is_still_the_person() (+23 more)

### Community 42 - "ModelBrain"
Cohesion: 0.13
Nodes (7): test_check_rejects_a_citation_no_tool_returned(), check(), Citation, ModelBrain, Proposal, Call, QueryLog

### Community 43 - "match"
Cohesion: 0.10
Nodes (21): match(), Matches, found(), test_a_known_address_is_an_email_span_of_its_owner(), test_an_address_is_compared_folded(), test_an_alias_in_another_script(), test_an_exact_spelling_is_not_reported_as_fuzzy(), test_any_other_address_is_an_email_span_with_no_owner() (+13 more)

### Community 44 - "Span"
Cohesion: 0.10
Nodes (11): Pass2Unavailable, run_pass2(), SpanModel, StubModel, _digits(), find_phones(), Span, test_model_spans_are_returned_as_a_tuple() (+3 more)

### Community 45 - "handle_api"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "replace.py"
Cohesion: 0.14
Nodes (10): _edit(), _merged(), pass1(), pass1_edits(), _rewrite(), _shift(), to_original(), test_pass1_writes_phone_as_a_token() (+2 more)

### Community 47 - "store.py"
Cohesion: 0.11
Nodes (5): IncidentView, LinkView, PartRef, describe(), show_incident()

### Community 48 - "test_anonymizer.py"
Cohesion: 0.10
Nodes (29): Pass1Anonymizer, anon(), BrokenModel, builds(), directory(), FakeModel, record(), test_a_hint_pass2_covers_is_resolved() (+21 more)

### Community 49 - "pytest"
Cohesion: 0.15
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.12
Nodes (15): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+7 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "variants"
Cohesion: 0.15
Nodes (18): variants(), spans(), test_a_form_of_two_people_on_shift_is_a_shared_name(), test_a_fuzzy_hit_on_a_common_word_is_a_hint(), test_a_fuzzy_hit_on_a_name_that_is_itself_a_word_is_a_hint(), test_a_loser_keeps_only_the_part_nothing_replaced(), test_a_match_within_the_winner_is_not_a_hint(), test_a_shared_name_next_to_one_persons_name_merges_to_that_person() (+10 more)

### Community 57 - "ControlArchive"
Cohesion: 0.14
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 60 - "pytest"
Cohesion: 0.19
Nodes (12): check_endpoint(), EndpointRefused, test_fixture_path_refuses_real_file_names(), test_fixture_path_refuses_to_leave_fixtures(), span_model(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted() (+4 more)

### Community 61 - "test_boundaries.py"
Cohesion: 0.23
Nodes (7): _field_notes(), test_anonymized_counter_notes_follow_q10(), _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 64 - "test_matcher.py"
Cohesion: 0.14
Nodes (21): role_token(), directory(), mark_on_shift(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced(), test_a_common_word_in_all_caps_is_a_hint(), test_a_common_word_in_lower_case_mid_sentence_is_an_ordinary_word(), test_a_short_name_inside_a_full_name_is_not_matched_twice() (+13 more)

### Community 67 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 68 - "json"
Cohesion: 0.24
Nodes (6): write_archive(), test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 69 - "test_wordlists.py"
Cohesion: 0.14
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 71 - "possessive"
Cohesion: 0.25
Nodes (6): possessive(), test_adjacent_hits_of_one_person_merge(), test_hits_that_do_not_merge(), test_misspellings_over_the_limit_or_not_fuzzy(), test_misspellings_within_the_limit(), test_the_span_stops_before_the_possessive_suffix()

### Community 72 - "handle_api"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 78 - "fixture"
Cohesion: 0.33
Nodes (5): directory(), shifts(), directory(), on_shift(), directory()

## Knowledge Gaps
- **30 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `plan.py`, `Viewer HTTP API`, `generate`, `llm_config.py`, `diagnose`, `linker.py`, `ModelBrain`, `plot_element`, `As-of Calendar Reads`, `store.py`, `Settings`, `pytest`, `test_agent.py`, `precedents.py`, `StoredEntry`, `dataclasses`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06282847587195413 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `test_model.py`, `matcher.py`, `possessive`, `test_replace.py`, `.trace`, `match`, `replace.py`, `test_anonymizer.py`, `test_types.py`, `test_phones.py`, `dataclasses`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._
- **Are the 14 inferred relationships involving `Span` (e.g. with `_Counts` and `_covers()`) actually correct?**
  _`Span` has 14 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.083710407239819 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `_Gen` to `.review_precedents`, `plan.py`, `generate`, `generator.py`, `.finish_planted`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._