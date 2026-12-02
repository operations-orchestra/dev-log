# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 82 files · ~82,705 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 104 files seen (21%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1785 nodes · 4402 edges · 84 communities (57 shown, 27 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 354 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- _Gen
- Viewer HTTP API
- Viewer App Script
- generate
- RecordStore
- Entry
- orchestra_cli.py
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
- toy.py
- test_model.py
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- variants.py
- test_people.py
- .get
- diagnose
- test_replace.py
- ModelBrain
- test_matcher.py
- StubModel
- server.py
- anonymizer.py
- store.py
- test_anonymizer.py
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- sample
- normalise.py
- anonymizer/tests/conftest.py
- pathlib
- span_model
- test_boundaries.py
- .trace
- Settings
- ModelBrain
- json
- test_wordlists.py
- .audit
- trigger_for
- anonymizer/model.py
- Viewer Entry Rendering
- test_conftest.py
- _ListDirectory

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 71 edges
3. `Span` - 52 edges
4. `ShiftList` - 46 edges
5. `Person` - 40 edges
6. `YamlPeopleDirectory` - 38 edges
7. `variants()` - 36 edges
8. `_Gen` - 34 edges
9. `normalise()` - 32 edges
10. `Pass1Anonymizer` - 31 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `_brain()` --calls--> `ScriptedBrain`  [INFERRED]
  example-device/orchestra_cli.py → orchestrator/orchestrator/agent.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (84 total, 27 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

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
Cohesion: 0.11
Nodes (6): Series, Sparsifier, StatusRule, Entry, overlaps(), to_iso()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.05
Nodes (29): ControlArchive, _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main() (+21 more)

### Community 8 - "json"
Cohesion: 0.10
Nodes (21): _anonymizer(), _check_example(), load_records(), main(), report(), run(), _files(), people() (+13 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "test_raw_text.py"
Cohesion: 0.06
Nodes (28): check_example(), _entries(), _form(), _iso(), _mention(), _people(), _Person, raw_records() (+20 more)

### Community 12 - "RawRecord"
Cohesion: 0.09
Nodes (8): test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.11
Nodes (9): info(), marks_detector(), plot_element(), bar(), dt(), tick(), test_info_lists_incidents(), test_plot_writes_a_png() (+1 more)

### Community 15 - "generator.py"
Cohesion: 0.13
Nodes (15): test_person_fields_in_plan_order(), DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model() (+7 more)

### Community 16 - "Settings"
Cohesion: 0.22
Nodes (6): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature()

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (24): test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+16 more)

### Community 18 - "normalise"
Cohesion: 0.18
Nodes (17): normalise(), test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents(), test_folding_by_character_equals_folding_the_whole_name() (+9 more)

### Community 19 - "test_phones.py"
Cohesion: 0.12
Nodes (20): phone_pattern(), directory(), PhoneModel, phones(), shifts(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+12 more)

### Community 20 - "test_audit.py"
Cohesion: 0.16
Nodes (19): AuditScore, export(), score(), reviewed(), test_a_mark_missing_from_the_raw_text_stops_scoring_without_showing_it(), test_a_partly_covered_occurrence_is_missed(), test_a_wrong_replacement_matching_no_span_stops_scoring(), test_an_occurrence_split_over_two_spans_counts_as_covered() (+11 more)

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (31): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_aliases() (+23 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), _parts(), summary(), _symptoms(), symptom_kind()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 24 - "DqmArchive"
Cohesion: 0.11
Nodes (4): DqmArchive, test_quality_numbers_stay_in_the_source_only_changes_are_entries(), _call(), handle_api()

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
Cohesion: 0.13
Nodes (9): _covered(), _entry(), _key(), _occurrences(), Traced, apply_marks(), _marks(), Pass1Report (+1 more)

### Community 32 - "test_model.py"
Cohesion: 0.08
Nodes (27): check_endpoint(), EndpointRefused, Pass2Unavailable, run_pass2(), SpanModel, Fails, FindsMark, Returns (+19 more)

### Community 33 - "matcher.py"
Cohesion: 0.09
Nodes (19): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), _outside(), _overlap() (+11 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.09
Nodes (19): SpacyModel, directory(), _FailsOn, record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span() (+11 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.11
Nodes (14): family_parts(), particle_forms(), variant_forms(), _directory_spellings(), _given_forms(), _given_initials(), _initial_forms(), _is_initials() (+6 more)

### Community 38 - "test_people.py"
Cohesion: 0.14
Nodes (22): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+14 more)

### Community 39 - ".get"
Cohesion: 0.09
Nodes (26): on_shift(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), directory() (+18 more)

### Community 40 - "diagnose"
Cohesion: 0.15
Nodes (8): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), Brain, diagnose(), Trigger

### Community 41 - "test_replace.py"
Cohesion: 0.11
Nodes (32): author_role(), pass2(), rewrite_fields(), test_pass2_writes_phone_as_a_token(), alone(), model_span(), run(), test_a_capitalised_common_word_used_as_a_product_name_is_replaced() (+24 more)

### Community 42 - "ModelBrain"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 43 - "test_matcher.py"
Cohesion: 0.08
Nodes (56): match(), variants(), directory(), found(), mark_on_shift(), spans(), test_a_common_word_at_a_sentence_or_line_start_is_a_hint(), test_a_common_word_capitalised_mid_sentence_is_replaced() (+48 more)

### Community 44 - "StubModel"
Cohesion: 0.24
Nodes (8): StubModel, test_the_stub_finds_nothing(), test_the_stub_gives_no_spans(), record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting()

### Community 45 - "server.py"
Cohesion: 0.12
Nodes (12): package_dir(), source_path(), Current, find_records(), make_handler(), do_GET(), do_POST(), _send() (+4 more)

### Community 46 - "anonymizer.py"
Cohesion: 0.07
Nodes (24): _Counts, _union(), Matches, role_token(), shared_roles(), _short(), _trie(), _edit() (+16 more)

### Community 47 - "store.py"
Cohesion: 0.11
Nodes (5): IncidentView, LinkView, PartRef, describe(), show_incident()

### Community 48 - "test_anonymizer.py"
Cohesion: 0.10
Nodes (30): Pass1Anonymizer, anon(), BrokenModel, builds(), directory(), FakeModel, record(), shifts() (+22 more)

### Community 49 - "pytest"
Cohesion: 0.15
Nodes (11): test_person_is_frozen_and_hashable(), test_unknown_id_raises_key_error(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip() (+3 more)

### Community 50 - "test_agent.py"
Cohesion: 0.22
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "sample"
Cohesion: 0.26
Nodes (12): _quotas(), sample(), ids(), population(), test_a_sample_larger_than_the_population_takes_everything(), test_another_seed_gives_another_sample(), test_n_must_not_be_negative(), test_records_with_unresolved_hints_are_added_up_to_the_cap() (+4 more)

### Community 57 - "normalise.py"
Cohesion: 0.19
Nodes (5): _clusters(), _combines(), _fold(), _is_accent(), Normalised

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "pathlib"
Cohesion: 0.12
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 61 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 62 - ".trace"
Cohesion: 0.12
Nodes (3): Anonymized, Summarizer, Summary

### Community 64 - "Settings"
Cohesion: 0.32
Nodes (5): test_confidence_learns_from_reviews_and_evidence(), ScriptedBrain, score(), Settings, verdict()

### Community 68 - "json"
Cohesion: 0.32
Nodes (5): test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 69 - "test_wordlists.py"
Cohesion: 0.13
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 73 - "anonymizer/model.py"
Cohesion: 0.11
Nodes (6): _allowlist(), _is_local_ip(), ModelLoadError, Pass1Result, jargon_terms(), test_the_model_finds_a_name_pass1_missed()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

## Knowledge Gaps
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `generate`, `orchestra_cli.py`, `trigger_for`, `diagnose`, `linker.py`, `ModelBrain`, `plot_element`, `As-of Calendar Reads`, `store.py`, `generator.py`, `pytest`, `Settings`, `precedents.py`, `pathlib`, `StoredEntry`?**
  _High betweenness centrality (0.070) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `RecordTools` connect `RecordTools` to `Settings`, `ModelBrain`, `diagnose`, `ModelBrain`, `Settings`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._
- **Are the 12 inferred relationships involving `Span` (e.g. with `_covers()` and `Matches`) actually correct?**
  _`Span` has 12 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `_Gen` to `.review_precedents`, `plan.py`, `generate`, `generator.py`, `.finish_planted`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._