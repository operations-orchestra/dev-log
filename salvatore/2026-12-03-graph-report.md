# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 87 files · ~88,097 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 109 files seen (20%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1954 nodes · 4857 edges · 93 communities (66 shown, 27 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 363 edges (avg confidence: 0.89)
- Token cost: 450,718 input · 0 output

## Community Hubs (Navigation)
- test_shiftlist.py
- _Gen
- Viewer HTTP API
- Viewer App Script
- generate
- RecordStore
- llm_config.py
- orchestra_cli.py
- toy.py
- test_viewer.py
- linker.py
- probe.py
- RawRecord
- plot_element
- test_wordlists.py
- generator.py
- .get
- test_types.py
- Normalised
- test_referee.py
- audit.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- RecordTools
- load_probe_set
- score
- test_model.py
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- variants.py
- test_people.py
- author_role
- test_replace.py
- agent.py
- test_matcher.py
- .open
- Span
- StoredEntry
- test_anonymizer.py
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- anonymizer/model.py
- diagnose
- anonymizer/tests/conftest.py
- typing
- aggregator/__init__.py
- test_audit.py
- summarizer/__init__.py
- QueryLog
- test_raw_text.py
- check_endpoint
- json
- server.py
- person_variants
- test_boundaries.py
- referee.py
- run_pass2
- ._rewrite
- Viewer Entry Rendering
- test_conftest.py
- ModelBrain
- Settings
- make_handler
- AuditScore
- StubLlama
- FakeDoc
- SourceAdapter
- _FailsOn

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 71 edges
3. `Span` - 62 edges
4. `ShiftList` - 46 edges
5. `Person` - 40 edges
6. `YamlPeopleDirectory` - 38 edges
7. `variants()` - 38 edges
8. `Pass1Anonymizer` - 36 edges
9. `_Gen` - 34 edges
10. `normalise()` - 32 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `traced()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_audit.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py
- `test_strip_author()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_replace.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (93 total, 27 thin omitted)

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

### Community 6 - "llm_config.py"
Cohesion: 0.14
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.06
Nodes (26): describe(), show_incident(), ControlArchive, _as_of(), _ask(), _demo(), _export_static(), _info() (+18 more)

### Community 8 - "toy.py"
Cohesion: 0.06
Nodes (38): _occurrences(), _anonymizer(), apply_marks(), _check_example(), _label(), load_model(), load_records(), main() (+30 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.14
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "probe.py"
Cohesion: 0.13
Nodes (19): format_report(), main(), Outcome, _pair(), parse_referee(), run_probe(), _score(), summarise() (+11 more)

### Community 12 - "RawRecord"
Cohesion: 0.10
Nodes (6): CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter

### Community 13 - "plot_element"
Cohesion: 0.12
Nodes (7): info(), marks_detector(), plot_element(), bar(), dt(), tick(), scope()

### Community 14 - "test_wordlists.py"
Cohesion: 0.15
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 15 - "generator.py"
Cohesion: 0.18
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - ".get"
Cohesion: 0.12
Nodes (22): test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), test_one_person_is_on_call_but_never_on_shift(), test_the_example_lists_only_synthetic_people() (+14 more)

### Community 17 - "test_types.py"
Cohesion: 0.13
Nodes (20): test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name(), test_example_counts_match_its_tokens() (+12 more)

### Community 19 - "test_referee.py"
Cohesion: 0.18
Nodes (15): LlamaReferee, TagReferee, hint(), llama(), test_a_fixed_policy_always_gives_its_verdict(), test_a_server_error_raises(), test_an_answer_that_is_not_person_or_word_raises(), test_an_unreachable_server_raises() (+7 more)

### Community 20 - "audit.py"
Cohesion: 0.16
Nodes (11): _entry(), export(), _key(), _quotas(), Traced, test_export_goes_only_into_a_folder_named_audit(), test_export_is_readable_by_its_owner_only(), test_export_never_overwrites_a_sample() (+3 more)

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (30): Person, directory(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name(), test_aliases(), test_both_name_orders() (+22 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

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
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 30 - "load_probe_set"
Cohesion: 0.14
Nodes (11): _find(), load_probe_set(), ProbeItem, ProbeSetError, items(), items(), test_a_word_missing_from_its_sentence_is_refused(), test_an_invalid_label_names_file_and_line() (+3 more)

### Community 31 - "score"
Cohesion: 0.21
Nodes (12): _covered(), score(), reviewed(), test_a_mark_missing_from_the_raw_text_stops_scoring_without_showing_it(), test_a_partly_covered_occurrence_is_missed(), test_a_wrong_replacement_matching_no_span_stops_scoring(), test_an_occurrence_split_over_two_spans_counts_as_covered(), test_marks_match_whole_words_only() (+4 more)

### Community 32 - "test_model.py"
Cohesion: 0.15
Nodes (11): SpanModel, FindsMark, span_model(), test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model(), test_find_takes_the_rewritten_text_and_the_hints(), test_model_spans_are_returned_as_a_tuple(), test_spans_index_the_text_the_model_read() (+3 more)

### Community 33 - "matcher.py"
Cohesion: 0.11
Nodes (15): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), outside(), _overlap() (+7 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.11
Nodes (17): SpacyModel, directory(), record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span(), test_a_pipeline_that_does_not_load_stops_start_up() (+9 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.09
Nodes (28): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), particle_forms(), variant_forms() (+20 more)

### Community 38 - "test_people.py"
Cohesion: 0.10
Nodes (28): YamlPeopleDirectory, example(), _ListDirectory, merged(), test_a_class_missing_a_method_is_not_a_directory(), test_any_class_with_get_ids_refresh_is_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line() (+20 more)

### Community 39 - "author_role"
Cohesion: 0.22
Nodes (7): shared_roles(), author_role(), test_a_common_word_author_is_still_the_person(), test_a_shared_name_author_gets_the_shared_roles(), test_an_author_not_on_shift_has_no_role(), test_an_author_that_is_no_one_on_shift_has_no_role(), test_the_author_role()

### Community 41 - "test_replace.py"
Cohesion: 0.10
Nodes (40): pass2(), rewrite_fields(), token_stretches(), alone(), directory(), mark_hint(), model_span(), on_shift() (+32 more)

### Community 42 - "agent.py"
Cohesion: 0.21
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 43 - "test_matcher.py"
Cohesion: 0.06
Nodes (68): match(), Matches, _position(), possessive(), role_token(), variants(), directory(), found() (+60 more)

### Community 45 - ".open"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "Span"
Cohesion: 0.07
Nodes (23): _digits(), find_phones(), clip(), _edit(), _fitting(), _merged(), pass1(), pass1_edits() (+15 more)

### Community 48 - "test_anonymizer.py"
Cohesion: 0.05
Nodes (63): Pass1Anonymizer, StubModel, phone_pattern(), anon(), BrokenModel, builds(), directory(), FakeModel (+55 more)

### Community 49 - "pytest"
Cohesion: 0.08
Nodes (13): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+5 more)

### Community 50 - "test_agent.py"
Cohesion: 0.24
Nodes (9): call(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs(), test_every_scripted_answer_on_the_planted_cases_passes_the_check(), test_fig2_new_then_known(), test_git_holds_only_an_example_without_keys() (+1 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "anonymizer/model.py"
Cohesion: 0.20
Nodes (3): _allowlist(), _is_local_ip(), jargon_terms()

### Community 57 - "diagnose"
Cohesion: 0.14
Nodes (9): seen(), _fake_model(), do_POST(), test_model_brain_citations_are_checked(), test_model_brain_speaks_the_tool_calling_protocol(), Brain, diagnose(), Trigger (+1 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "typing"
Cohesion: 0.08
Nodes (3): status_changes(), StatusRule, safe()

### Community 60 - "aggregator/__init__.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 61 - "test_audit.py"
Cohesion: 0.37
Nodes (11): sample(), ids(), population(), test_a_sample_larger_than_the_population_takes_everything(), test_another_seed_gives_another_sample(), test_n_must_not_be_negative(), test_records_with_unresolved_hints_are_added_up_to_the_cap(), test_rounding_keeps_the_total_and_gives_small_sources_their_share() (+3 more)

### Community 62 - "summarizer/__init__.py"
Cohesion: 0.10
Nodes (4): Anonymized, Anonymizer, Summarizer, Summary

### Community 64 - "QueryLog"
Cohesion: 0.19
Nodes (5): test_check_rejects_a_citation_no_tool_returned(), check(), Proposal, Call, QueryLog

### Community 66 - "test_raw_text.py"
Cohesion: 0.05
Nodes (33): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _Person (+25 more)

### Community 67 - "check_endpoint"
Cohesion: 0.24
Nodes (9): check_endpoint(), EndpointRefused, test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused(), test_host_names_are_compared_without_case_or_trailing_dot(), test_hosted_endpoints_are_refused() (+1 more)

### Community 68 - "json"
Cohesion: 0.24
Nodes (6): write_archive(), test_static_demo_holds_the_finished_record_and_every_replay_step(), build_bundle(), put(), export(), key()

### Community 69 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 70 - "person_variants"
Cohesion: 0.17
Nodes (7): _given_forms(), _is_initials(), _is_short(), person_variants(), test_every_form_is_a_variant_of_that_person(), test_initials_listed_as_a_nickname_have_kind_initials(), test_longer_forms_are_not_short()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "referee.py"
Cohesion: 0.11
Nodes (6): ModelLoadError, HintReferee, mark_hint(), RefereeError, test_a_failing_call_is_counted_not_scored(), judge()

### Community 73 - "run_pass2"
Cohesion: 0.11
Nodes (12): Pass2Unavailable, run_pass2(), Fails, Returns, test_a_failing_model_raises_pass2_unavailable(), test_loopback_and_rfc1918_endpoints_are_accepted(), test_output_that_breaks_the_contract_raises_pass2_unavailable(), test_pass2_unavailable_is_exported_by_the_package() (+4 more)

### Community 74 - "._rewrite"
Cohesion: 0.19
Nodes (5): _Counts, _union(), to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 77 - "ModelBrain"
Cohesion: 0.24
Nodes (3): _brain(), Citation, ModelBrain

### Community 82 - "Settings"
Cohesion: 0.27
Nodes (6): test_confidence_learns_from_reviews_and_evidence(), agent_report(), ScriptedBrain, score(), Settings, verdict()

### Community 83 - "make_handler"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

### Community 85 - "StubLlama"
Cohesion: 0.29
Nodes (3): test_main_against_a_stub_llm_writes_json(), make(), StubLlama

### Community 86 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

## Knowledge Gaps
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `QueryLog`, `Viewer HTTP API`, `generate`, `llm_config.py`, `orchestra_cli.py`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `Settings`, `precedents.py`, `diagnose`, `typing`, `aggregator/__init__.py`?**
  _High betweenness centrality (0.089) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `test_model.py`, `matcher.py`, `test_spacy_model.py`, `referee.py`, `run_pass2`, `._rewrite`, `probe.py`, `test_replace.py`, `test_matcher.py`, `toy.py`, `test_anonymizer.py`, `test_types.py`, `test_referee.py`, `anonymizer/model.py`, `load_probe_set`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `ShiftList` connect `test_shiftlist.py` to `test_spacy_model.py`, `toy.py`, `Span`, `test_anonymizer.py`, `shiftlist.py`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._