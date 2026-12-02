# Graph Report - operations-orchestra  (2026-12-02)

## Corpus Check
- 82 files · ~85,064 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 22 file(s) not represented in the graph (top: (none) 19, .lock 1, .css 1)
- WARNING: 22 of 104 files seen (21%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1847 nodes · 4561 edges · 80 communities (55 shown, 25 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 347 edges (avg confidence: 0.89)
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
- test_toy.py
- test_viewer.py
- linker.py
- json
- RawRecord
- plot_element
- test_wordlists.py
- generator.py
- Entry
- test_types.py
- normalise
- ControlArchive
- test_audit.py
- test_variants.py
- precedents.py
- Viewer Rendering Helpers
- DqmArchive
- shiftlist.py
- install-tools.sh
- setup-workspace.sh
- typing
- run
- toy.py
- ToyReport
- matcher.py
- plan.py
- test_spacy_model.py
- Viewer Navigation
- variants.py
- test_people.py
- author_role
- test_replace.py
- test_matcher.py
- .open
- replace.py
- store.py
- test_anonymizer.py
- pytest
- test_agent.py
- quality.py
- Viewer Page Mounting
- Viewer Charts
- _describe_module
- Span
- anonymizer/tests/conftest.py
- readings.py
- summarizer/__init__.py
- raw_text.py
- json
- server.py
- _Person
- test_as_of.py
- ModelLoadError
- test_model.py
- ._rewrite
- Viewer Entry Rendering
- test_conftest.py
- _ListDirectory
- make_handler

## God Nodes (most connected - your core abstractions)
1. `RecordStore` - 122 edges
2. `match()` - 71 edges
3. `Span` - 51 edges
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

## Communities (80 total, 25 thin omitted)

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
Nodes (15): preset(), generate(), SizeBudgetError, end(), store(), tiny(), test_budget_above_hard_cap_is_refused(), test_budget_too_small_is_refused() (+7 more)

### Community 5 - "RecordStore"
Cohesion: 0.04
Nodes (4): RecordStore, scope(), meta(), profiles()

### Community 6 - "llm_config.py"
Cohesion: 0.16
Nodes (8): test_profiles_keep_keys_out_of_the_file_and_out_of_sight(), config_path(), ConfigError, get_profile(), keys_path(), load_profiles(), Profile, read_keys_file()

### Community 7 - "orchestra_cli.py"
Cohesion: 0.21
Nodes (15): _as_of(), _ask(), _demo(), _export_static(), _info(), main(), _open(), _plot() (+7 more)

### Community 8 - "test_toy.py"
Cohesion: 0.12
Nodes (19): main(), report(), _files(), _Finds, people(), test_an_oncall_list_already_in_the_set_is_kept(), test_main_prints_the_report(), test_main_prints_the_score() (+11 more)

### Community 9 - "test_viewer.py"
Cohesion: 0.13
Nodes (19): call(), _known_times(), test_built_page_examples_are_real_rows(), test_demo_endpoint_lists_each_planted_case_with_its_entries(), test_detector_map_shows_state_at_the_time_control(), test_diff_lists_what_was_learned_in_between(), test_incident_and_entry_pages_hide_what_is_not_yet_known(), test_interfaces_page_is_read_from_the_skeletons() (+11 more)

### Community 11 - "json"
Cohesion: 0.13
Nodes (18): _marks(), _names(), people_files(), _phones(), raw(), test_authors_and_names_come_from_the_people_file(), test_every_mark_occurs_as_a_whole_word_in_the_raw_text(), test_no_name_is_left_unmarked() (+10 more)

### Community 12 - "RawRecord"
Cohesion: 0.07
Nodes (8): Anonymizer, CertificationAdapter, DataQualityAdapter, DowntimeAdapter, ElogAdapter, RawRecord, RunControlAdapter, SourceAdapter

### Community 13 - "plot_element"
Cohesion: 0.09
Nodes (12): describe(), info(), marks_detector(), plot_element(), bar(), dt(), tick(), show_incident() (+4 more)

### Community 14 - "test_wordlists.py"
Cohesion: 0.15
Nodes (11): common_words(), load_word_lists(), _entries(), test_common_en_has_the_words_that_are_also_given_names(), test_common_en_holds_lower_case_words_only(), test_default_lists_are_the_tracked_files(), test_jargon_has_the_cms_workbook_glossary_terms(), test_jargon_leaves_out_glossary_terms_that_are_given_names() (+3 more)

### Community 15 - "generator.py"
Cohesion: 0.16
Nodes (7): DeviceConfig, estimate_bytes(), estimate_rows(), fit_to_budget(), build_model(), DeviceModel, write_model()

### Community 16 - "Entry"
Cohesion: 0.12
Nodes (5): Series, Sparsifier, StatusRule, Entry, overlaps()

### Community 17 - "test_types.py"
Cohesion: 0.09
Nodes (26): test_find_takes_the_rewritten_text_and_the_hints(), test_the_anonymized_notes_name_the_phone_token(), _call_kwargs(), _field_notes(), _span(), test_anonymized_counter_notes_follow_q10(), test_anonymized_docstring_names_the_tokens(), test_example_author_role_is_the_role_of_their_own_name() (+18 more)

### Community 18 - "normalise"
Cohesion: 0.14
Nodes (18): normalise(), Normalised, test_a_collapsed_run_maps_back_to_the_whole_run(), test_a_soft_hyphen_is_dropped(), test_a_span_inside_an_expanded_char_covers_the_whole_char(), test_every_word_round_trips(), test_family_parts(), test_fold_nfkc_casefold_strip_accents() (+10 more)

### Community 19 - "ControlArchive"
Cohesion: 0.15
Nodes (3): ControlArchive, test_archive_reads_respect_as_of(), test_the_record_holds_no_time_series()

### Community 20 - "test_audit.py"
Cohesion: 0.08
Nodes (34): AuditScore, _entry(), export(), _key(), _quotas(), sample(), score(), Traced (+26 more)

### Community 21 - "test_variants.py"
Cohesion: 0.07
Nodes (52): Person, test_loads_the_example_directory(), test_overlay_adds_nicknames_spellings_aliases(), test_overlay_adds_no_people(), test_overlay_keeps_the_directory_fields(), test_people_without_overlay_entry_are_unchanged(), test_without_overlay_the_overlay_fields_are_empty(), test_one_person_is_on_call_but_never_on_shift() (+44 more)

### Community 22 - "precedents.py"
Cohesion: 0.19
Nodes (9): precedents(), ask_time(), at_moment(), compare(), first_ask_time(), _parts(), summary(), _symptoms() (+1 more)

### Community 23 - "Viewer Rendering Helpers"
Cohesion: 0.20
Nodes (18): answerKey(), elLink(), empty(), entryLink(), erDiagram(), esc(), fmt(), fmtFull() (+10 more)

### Community 25 - "shiftlist.py"
Cohesion: 0.05
Nodes (20): _apply_overlay(), _build(), _File, _names(), PeopleDirectory, PeopleFileError, _person(), _read_directory() (+12 more)

### Community 26 - "install-tools.sh"
Cohesion: 0.70
Nodes (4): bad(), have(), ok(), install-tools.sh script

### Community 28 - "typing"
Cohesion: 0.07
Nodes (23): _brain(), test_confidence_learns_from_reviews_and_evidence(), test_model_brain_citations_are_checked(), agent_report(), Brain, Citation, diagnose(), ModelBrain (+15 more)

### Community 30 - "run"
Cohesion: 0.17
Nodes (11): _anonymizer(), apply_marks(), _check_example(), load_records(), _marks(), run(), test_a_sampled_record_without_marks_stops_scoring(), test_a_second_run_needs_force() (+3 more)

### Community 31 - "toy.py"
Cohesion: 0.17
Nodes (8): _covered(), _occurrences(), SpanModel, _label(), load_model(), _measure(), _Pass, _wrong()

### Community 33 - "matcher.py"
Cohesion: 0.09
Nodes (18): _covers(), _email(), _exact(), _fuzzy(), _limit(), _merge(), outside(), _overlap() (+10 more)

### Community 34 - "plan.py"
Cohesion: 0.19
Nodes (9): _build_fills(), segment(), build_plan(), interrupt(), place(), _build_runs(), Fill, Plan (+1 more)

### Community 35 - "test_spacy_model.py"
Cohesion: 0.09
Nodes (19): SpacyModel, directory(), _FailsOn, record(), shifts(), sm(), test_a_jargon_term_tagged_as_a_person_is_dropped(), test_a_person_becomes_a_model_name_span() (+11 more)

### Community 36 - "Viewer Navigation"
Cohesion: 0.24
Nodes (14): drawBar(), drawNav(), exitReplay(), loadRecord(), makeSortable(), openRecordPanel(), render(), setAsOf() (+6 more)

### Community 37 - "variants.py"
Cohesion: 0.09
Nodes (18): _clusters(), _combines(), family_parts(), _fold(), _is_accent(), particle_forms(), variant_forms(), _directory_spellings() (+10 more)

### Community 38 - "test_people.py"
Cohesion: 0.13
Nodes (26): YamlPeopleDirectory, example(), merged(), test_a_class_missing_a_method_is_not_a_directory(), test_bad_directory_names_file_and_line(), test_bad_overlay_names_file_and_line(), test_bad_value_names_the_line_of_its_field(), test_emails_and_logins_are_optional() (+18 more)

### Community 39 - "author_role"
Cohesion: 0.17
Nodes (9): shared_roles(), author_role(), strip_author(), test_a_common_word_author_is_still_the_person(), test_a_shared_name_author_gets_the_shared_roles(), test_an_author_not_on_shift_has_no_role(), test_an_author_that_is_no_one_on_shift_has_no_role(), test_strip_author() (+1 more)

### Community 41 - "test_replace.py"
Cohesion: 0.10
Nodes (40): pass2(), rewrite_fields(), token_stretches(), alone(), directory(), mark_hint(), model_span(), on_shift() (+32 more)

### Community 43 - "test_matcher.py"
Cohesion: 0.06
Nodes (65): match(), _position(), role_token(), variants(), directory(), found(), mark_on_shift(), on_shift() (+57 more)

### Community 45 - ".open"
Cohesion: 0.24
Nodes (5): Current, find_records(), make_server(), record_info(), serve()

### Community 46 - "replace.py"
Cohesion: 0.10
Nodes (13): Matches, clip(), _edit(), _fitting(), _merged(), pass1(), pass1_edits(), resolve_hints() (+5 more)

### Community 47 - "store.py"
Cohesion: 0.07
Nodes (6): _entry(), IncidentView, LinkView, PartRef, StoredEntry, Call

### Community 48 - "test_anonymizer.py"
Cohesion: 0.05
Nodes (62): Pass1Anonymizer, StubModel, phone_pattern(), anon(), BrokenModel, builds(), directory(), FakeModel (+54 more)

### Community 49 - "pytest"
Cohesion: 0.15
Nodes (9): _entry(), fresh(), test_a_correction_adds_a_version_and_keeps_the_old_entry(), test_create_refuses_to_overwrite(), test_entry_must_name_a_producer_and_cannot_be_known_before_it_happened(), test_entry_round_trip(), test_incident_labels_are_write_once(), test_opened_record_is_read_only() (+1 more)

### Community 50 - "test_agent.py"
Cohesion: 0.09
Nodes (17): seen(), call(), _fake_model(), do_POST(), pair(), run(), test_agent_report_judges_by_later_reviews_only(), test_check_rejects_a_citation_no_tool_returned() (+9 more)

### Community 53 - "Viewer Page Mounting"
Cohesion: 0.39
Nodes (9): api(), mapSvg(), mount(), mountAgent(), mountReplaySections(), mountTimeline(), parseT(), planted() (+1 more)

### Community 54 - "Viewer Charts"
Cohesion: 0.22
Nodes (9): buildChart(), hideTip(), niceTicks(), num(), showTip(), tickLabel(), ticks(), wireChart() (+1 more)

### Community 56 - "Span"
Cohesion: 0.13
Nodes (11): run_pass2(), Pass1Result, Span, test_model_spans_are_returned_as_a_tuple(), test_the_model_finds_a_name_pass1_missed(), test_person_fields_in_plan_order(), test_pass2_writes_phone_as_a_token(), test_pass1_rejects_a_hint_that_does_not_fit_the_rewritten_text() (+3 more)

### Community 58 - "anonymizer/tests/conftest.py"
Cohesion: 0.24
Nodes (3): fixture_path(), fixtures_dir(), _no_real_data_env()

### Community 59 - "readings.py"
Cohesion: 0.20
Nodes (3): status_changes(), StatusRule, write_archive()

### Community 62 - "summarizer/__init__.py"
Cohesion: 0.15
Nodes (3): Anonymized, Summarizer, Summary

### Community 66 - "raw_text.py"
Cohesion: 0.14
Nodes (12): check_example(), _d(), _entries(), _form(), _iso(), _mention(), _people(), _phone() (+4 more)

### Community 68 - "json"
Cohesion: 0.25
Nodes (7): test_static_demo_holds_the_finished_record_and_every_replay_step(), _call(), handle_api(), build_bundle(), put(), export(), key()

### Community 69 - "server.py"
Cohesion: 0.22
Nodes (3): package_dir(), source_path(), source_page()

### Community 73 - "test_model.py"
Cohesion: 0.06
Nodes (29): _allowlist(), check_endpoint(), EndpointRefused, _is_local_ip(), Pass2Unavailable, Fails, FindsMark, Returns (+21 more)

### Community 74 - "._rewrite"
Cohesion: 0.22
Nodes (5): _Counts, _union(), to_original(), test_to_original_maps_around_and_over_tokens(), back()

### Community 75 - "Viewer Entry Rendering"
Cohesion: 0.40
Nodes (5): clsTag(), describe(), dur(), entryRows(), knowledgeChart()

### Community 83 - "make_handler"
Cohesion: 0.60
Nodes (4): make_handler(), do_GET(), do_POST(), _send()

## Knowledge Gaps
- **25 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RecordStore` connect `RecordStore` to `Viewer HTTP API`, `generate`, `linker.py`, `plot_element`, `store.py`, `generator.py`, `pytest`, `test_agent.py`, `precedents.py`, `typing`?**
  _High betweenness centrality (0.119) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `RecordStore` (e.g. with `build_direct_links()` and `LinkRule`) actually correct?**
  _`RecordStore` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `test_shiftlist.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06373626373626373 - nodes in this community are weakly interconnected._
- **Why does `_Gen` connect `_Gen` to `.review_precedents`, `plan.py`, `generate`, `generator.py`, `.finish_planted`?**
  _High betweenness centrality (0.026) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Span` (e.g. with `test_span_fields_in_q8_order()` and `test_types_are_exported_from_the_package()`) actually correct?**
  _`Span` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Viewer HTTP API` be split into smaller, more focused modules?**
  _Cohesion score 0.08816326530612245 - nodes in this community are weakly interconnected._
- **Why does `Span` connect `Span` to `matcher.py`, `test_spacy_model.py`, `test_toy.py`, `test_replace.py`, `._rewrite`, `test_model.py`, `replace.py`, `test_anonymizer.py`, `test_types.py`?**
  _High betweenness centrality (0.026) - this node is a cross-community bridge._