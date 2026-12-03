# Graph Report - operations-orchestra  (2026-12-03)

## Corpus Check
- 88 files · ~91,296 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 110 files seen (20%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 2068 nodes · 5257 edges · 101 communities (71 shown, 30 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 441 edges (avg confidence: 0.9)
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
- test_probe.py
- RawRecord
- plot_element
- wordlists.py
- generator.py
- .get
- test_types.py
- test_referee_wiring.py
- test_referee.py
- test_phones.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- RecordTools
- load_probe_set
- pass2
- span_model
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- variants.py
- test_people.py
- author_role
- ControlArchive
- test_replace.py
- agent.py
- test_matcher.py
- .open
- replace.py
- StoredEntry
- Pass1Anonymizer
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- Span
- threading
- agent.py
- anonymizer/tests/conftest.py
- readings.py
- aggregator/__init__.py
- json
- anonymizer.py
- QueryLog
- test_raw_text.py
- anonymizer/model.py
- RefereeError
- pathlib
- person_variants
- test_boundaries.py
- referee.py
- run_pass2
- ._rewrite
- Viewer Entry Rendering
- test_conftest.py
- Entry
- re
- .audit
- make_handler
- call_with_deadline
- StubLlama
- FakeDoc
- Judge
- anon
- SourceAdapter
- _ListDirectory
- utils/__init__.py
- record
- _given_initials
- PhoneModel
- SentenceReferee
- directory

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 71 edges
3. `Span` - 69 edges
4. `Pass1Anonymizer` - 62 edges
5. `ShiftList` - 48 edges
6. `StubModel` - 43 edges
7. `Person` - 41 edges
8. `YamlPeopleDirectory` - 40 edges
9. `pass2()` - 39 edges
10. `variants()` - 38 edges

## Surprising Connections (you probably didn't know these)
- `test_git_holds_only_an_example_without_keys()` --calls--> `load_profiles()`  [INFERRED]
  example-device/tests/test_agent.py → orchestrator/orchestrator/llm_config.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_anonymizer.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_phones.py → example-device/adapters/base.py
- `record()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_referee_wiring.py → example-device/adapters/base.py
- `test_the_audit_leaves_out_records_the_referee_held_back()` --calls--> `RawRecord`  [INFERRED]
  anonymizer/tests/test_referee_wiring.py → example-device/adapters/base.py

## Import Cycles
- 2-file cycle: `example-device/example_device/__init__.py -> example-device/example_device/generator.py -> example-device/example_device/__init__.py`

## Communities (101 total, 30 thin omitted)

### Community 0 - "test_shiftlist.py"
Cohesion: 0.06
Nodes (62): ShiftFileError, ShiftList, _yaml_files(), crew(), example(), folders(), handover(), oncall_files() (+54 more)

### Community 1 - "_Gen"
Cohesion: 0.25
Nodes (3): _Gen, Fault, to_iso()

### Community 2 - "Viewer HTTP API"
Cohesion: 0.09
Nodes (30): agent(), ApiError, _archive_summary(), _as_of(), built(), demo_device(), demo_planted(), detector_map() (+22 more)

### Community 3 - "Viewer App Script"
Cohesion: 0.06
Nodes (33): ALIAS, CLASS_NAME, CMP, DROP, DV, ER_POS, HINT, KIND_LABEL (+25 more)

### Community 4 - "generate"
Cohesion: 0.11
Nodes (14): preset(), generate(), end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused(), test_different_seed_gives_different_record() (+6 more)

### Community 5 - "RecordStore"
Cohesion: 0.05
Nodes (3): RecordStore, scope(), meta()

### Community 6 - "llm_config.py"
Cohesion: 0.12
Nodes (9): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), profiles(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile (+1 more)

### Community 7 - "orchestra_cli.py"
Cohesion: 0.22
Nodes (16): check_example(), _as_of(), _ask(), _brain(), _demo(), _export_static(), _info(), main() (+8 more)

### Community 8 - "toy.py"
Cohesion: 0.05
Nodes (43): _covered(), _occurrences(), HintReferee, _anonymizer(), apply_marks(), _check_example(), _label(), load_model() (+35 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "test_probe.py"
Cohesion: 0.21
Nodes (7): parse_referee(), items(), test_a_hosted_llm_is_refused(), test_an_allowlisted_host_is_accepted(), test_bad_referee_specs_are_refused(), test_referee_specs(), test_the_docker_host_needs_an_explicit_allow()

### Community 12 - "RawRecord"
Cohesion: 0.08
Nodes (9): _Counts, strip_author(), test_strip_author(), CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord (+1 more)

### Community 13 - "plot_element"
Cohesion: 0.10
Nodes (11): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+3 more)

### Community 15 - "generator.py"
Cohesion: 0.14
Nodes (8): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), SizeBudgetError, build_model(), DeviceModel, write_model()

### Community 16 - ".get"
Cohesion: 0.10
Nodes (24): on_shift(), test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_unknown_id_raises_key_error(), test_without_overlay_the_overlay_fields_are_empty() (+16 more)

### Community 17 - "test_types.py"
Cohesion: 0.10
Nodes (25): Pass1Result, test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+17 more)

### Community 18 - "test_referee_wiring.py"
Cohesion: 0.08
Nodes (35): Pass2Unavailable, StubModel, FixedReferee, run_referee(), FailingReferee, FindsMark, HangingModel, HangingReferee (+27 more)

### Community 19 - "test_referee.py"
Cohesion: 0.20
Nodes (20): LlamaReferee, hint(), llama(), test_a_failed_call_is_retried_once(), test_a_fixed_policy_always_gives_its_verdict(), test_a_server_error_raises(), test_a_server_or_model_that_does_not_answer_fails_start_up(), test_a_slow_server_times_out_and_is_retried() (+12 more)

### Community 20 - "test_phones.py"
Cohesion: 0.15
Nodes (20): phone_pattern(), directory(), keep(), phones(), shifts(), test_a_bare_extension_is_left_alone(), test_a_country_not_set_keeps_its_national_numbers(), test_a_national_number_with_separators_is_a_phone_span() (+12 more)

### Community 21 - "test_variants.py"
Cohesion: 0.12
Nodes (31): Person, test_person_collections_become_tuples(), test_person_collections_default_to_empty_tuples(), test_person_is_frozen_and_hashable(), forms(), fuzzy_forms(), short_forms(), test_a_capitalised_nickname_is_a_name() (+23 more)

### Community 22 - "precedents.py"
Cohesion: 0.22
Nodes (8): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms()

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.07
Nodes (18): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, PeopleFileError, _person(), _read_directory() (+10 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "RecordTools"
Cohesion: 0.19
Nodes (3): test_the_agent_sees_nothing_after_the_moment(), RecordTools, ToolResult

### Community 30 - "load_probe_set"
Cohesion: 0.12
Nodes (14): _find(), format_report(), load_probe_set(), main(), _pair(), ProbeItem, ProbeSetError, items() (+6 more)

### Community 31 - "pass2"
Cohesion: 0.22
Nodes (21): pass2(), keep(), model_span(), run_with_tokens(), test_a_finder_span_elsewhere_does_not_confirm_the_hint(), test_a_hint_no_span_overlaps_is_left_when_the_referee_says_word(), test_a_hint_under_a_finder_span_is_never_sent_to_the_referee(), test_a_pass2_span_linked_to_someone_on_shift_gets_their_role() (+13 more)

### Community 33 - "matcher.py"
Cohesion: 0.11
Nodes (15): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), outside(), _overlap() (+7 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.08
Nodes (20): SpacyModel, jargon_terms(), directory(), _FailsOn, record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped() (+12 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.06
Nodes (37): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), normalise(), Normalised, particle_forms() (+29 more)

### Community 38 - "test_people.py"
Cohesion: 0.13
Nodes (23): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+15 more)

### Community 39 - "author_role"
Cohesion: 0.20
Nodes (8): shared_roles(), author_role(), test_a_common_word_author_is_still_the_person(), test_a_shared_name_author_gets_the_shared_roles(), test_an_author_not_on_shift_has_no_role(), test_an_author_that_is_no_one_on_shift_has_no_role(), test_the_author_role(), test_tokens()

### Community 40 - "ControlArchive"
Cohesion: 0.14
Nodes (4): ControlArchive, test_archive_reads_respect_as_of(), test_lv_trip_is_preceded_by_a_falling_voltage(), test_the_record_holds_no_time_series()

### Community 41 - "test_replace.py"
Cohesion: 0.14
Nodes (20): rewrite_fields(), alone(), directory(), mark_hint(), on_shift(), run(), test_a_capitalised_common_word_used_as_a_product_name_is_replaced(), test_a_common_word_name_at_every_sentence_start_is_left_to_pass_2() (+12 more)

### Community 42 - "agent.py"
Cohesion: 0.22
Nodes (7): learned_counts(), candidates(), incident_parts(), incident_symptoms(), kinds_of(), signature(), symptom_kind()

### Community 43 - "test_matcher.py"
Cohesion: 0.06
Nodes (64): match(), _position(), role_token(), variants(), directory(), found(), mark_on_shift(), spans() (+56 more)

### Community 45 - ".open"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "replace.py"
Cohesion: 0.13
Nodes (11): Matches, possessive(), clip(), _edit(), pass1(), pass1_edits(), _rewrite(), _shift() (+3 more)

### Community 48 - "Pass1Anonymizer"
Cohesion: 0.12
Nodes (32): Pass1Anonymizer, BrokenModel, FakeModel, record(), test_a_hint_no_span_overlaps_is_left_and_counted(), test_a_hint_pass2_covers_is_resolved(), test_a_hint_resolved_to_a_role_counts_as_replaced(), test_a_name_beside_a_token_is_replaced_and_the_token_kept() (+24 more)

### Community 49 - "pytest"
Cohesion: 0.16
Nodes (10): test_a_fixed_policy_takes_only_person_or_word(), _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once() (+2 more)

### Community 50 - "test_agent.py"
Cohesion: 0.12
Nodes (13): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_demo_command_runs() (+5 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 55 - "Span"
Cohesion: 0.12
Nodes (6): _fitting(), _merged(), resolve_hints(), Span, test_phone_is_a_span_kind(), test_each_of_several_hints_is_asked_once()

### Community 56 - "threading"
Cohesion: 0.12
Nodes (7): Posting, directory(), hugo_on_shift(), OnePerson, release(), shifts(), silent_server()

### Community 57 - "agent.py"
Cohesion: 0.11
Nodes (16): test_check_rejects_a_citation_no_tool_returned(), test_confidence_learns_from_reviews_and_evidence(), test_model_brain_citations_are_checked(), agent_report(), Brain, check(), Citation, diagnose() (+8 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 60 - "aggregator/__init__.py"
Cohesion: 0.13
Nodes (3): IncidentView, LinkView, PartRef

### Community 61 - "json"
Cohesion: 0.07
Nodes (36): AuditScore, export(), _quotas(), sample(), score(), ids(), population(), reviewed() (+28 more)

### Community 62 - "anonymizer.py"
Cohesion: 0.11
Nodes (7): _union(), _entry(), _key(), Traced, Anonymized, Summarizer, Summary

### Community 66 - "test_raw_text.py"
Cohesion: 0.06
Nodes (32): _d(), _entries(), _form(), _iso(), _mention(), _people(), _Person, _phone() (+24 more)

### Community 67 - "anonymizer/model.py"
Cohesion: 0.16
Nodes (11): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), test_an_allowlist_cannot_admit_a_hosted_api(), test_an_allowlisted_internal_domain_is_accepted_with_its_subdomains(), test_an_allowlisted_network_is_accepted(), test_anything_but_an_http_url_with_a_host_is_refused() (+3 more)

### Community 68 - "RefereeError"
Cohesion: 0.19
Nodes (10): Outcome, run_probe(), _score(), summarise(), RefereeError, test_a_failing_call_is_counted_not_scored(), judge(), test_always_person_catches_every_person_and_keeps_no_word() (+2 more)

### Community 69 - "pathlib"
Cohesion: 0.11
Nodes (5): _describe_module(), package_dir(), source_path(), source_spots(), source_page()

### Community 70 - "person_variants"
Cohesion: 0.15
Nodes (8): _directory_spellings(), _is_initials(), _is_short(), person_variants(), test_every_form_is_a_variant_of_that_person(), test_initials_listed_as_a_nickname_have_kind_initials(), test_longer_forms_are_not_short(), test_what_counts_as_initials()

### Community 71 - "test_boundaries.py"
Cohesion: 0.33
Nodes (5): _all_imports(), _folder(), _imports(), test_package_only_imports_what_it_may(), test_sql_lives_only_in_the_aggregator()

### Community 72 - "referee.py"
Cohesion: 0.11
Nodes (6): ModelLoadError, mark_hint(), TagReferee, test_every_backend_is_a_hint_referee(), test_the_hint_is_marked_where_it_is(), test_the_tag_backend_loads_a_real_pipeline()

### Community 73 - "run_pass2"
Cohesion: 0.09
Nodes (20): run_pass2(), SpanModel, Fails, FindsMark, Returns, test_a_class_with_find_is_a_span_model(), test_a_class_without_find_is_not_a_span_model(), test_a_failing_model_raises_pass2_unavailable() (+12 more)

### Community 74 - "._rewrite"
Cohesion: 0.17
Nodes (5): to_original(), token_stretches(), test_to_original_maps_around_and_over_tokens(), back(), test_token_stretches_index_the_rewritten_text()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 77 - "Entry"
Cohesion: 0.18
Nodes (4): Series, Sparsifier, StatusRule, Entry

### Community 78 - "re"
Cohesion: 0.18
Nodes (3): _digits(), find_phones(), safe()

### Community 83 - "make_handler"
Cohesion: 0.32
Nodes (6): _call(), handle_api(), make_handler(), do_GET(), do_POST(), _send()

### Community 85 - "StubLlama"
Cohesion: 0.25
Nodes (3): test_main_against_a_stub_llm_writes_json(), make(), StubLlama

### Community 86 - "FakeDoc"
Cohesion: 0.29
Nodes (3): fake_nlp(), nlp(), FakeDoc

### Community 87 - "Judge"
Cohesion: 0.29
Nodes (4): Judge, test_a_finder_span_clipped_away_confirms_nothing(), test_a_hint_the_referee_calls_a_person_gets_the_role(), test_a_hint_the_referee_calls_a_word_is_left()

### Community 88 - "anon"
Cohesion: 0.33
Nodes (4): anon(), builds(), directory(), shifts()

### Community 94 - "record"
Cohesion: 0.40
Nodes (5): record(), test_a_phone_number_inside_fields(), test_a_phone_number_next_to_an_address_and_a_possessive(), test_a_phone_token_is_counted_as_removed(), test_the_anonymizer_takes_the_countries_as_a_setting()

## Knowledge Gaps
- **30 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `QueryLog`, `Viewer HTTP API`, `generate`, `llm_config.py`, `linker.py`, `agent.py`, `Any`, `plot_element`, `StoredEntry`, `generator.py`, `pytest`, `precedents.py`, `agent.py`, `aggregator/__init__.py`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `YamlPeopleDirectory` connect `test_people.py` to `test_shiftlist.py`, `directory`, `test_spacy_model.py`, `toy.py`, `test_replace.py`, `test_matcher.py`, `.get`, `Pass1Anonymizer`, `test_referee_wiring.py`, `test_phones.py`, `test_variants.py`, `anon`, `shiftlist.py`, `threading`?**
  _High betweenness centrality (0.035) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.09013605442176871 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `toy.py`, `test_types.py`, `test_referee_wiring.py`, `test_referee.py`, `test_phones.py`, `load_probe_set`, `pass2`, `matcher.py`, `test_spacy_model.py`, `test_replace.py`, `replace.py`, `Pass1Anonymizer`, `anonymizer.py`, `anonymizer/model.py`, `referee.py`, `run_pass2`, `._rewrite`, `re`, `Judge`, `PhoneModel`?**
  _High betweenness centrality (0.034) - this node is a cross-community bridge._