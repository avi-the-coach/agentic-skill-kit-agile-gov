# Portable state contract
Private paths (relative to skill directory):
- origin.json: schema_version, repository, path, baseline_commit.
- profile/preferences.json: schema_version, explicit preferences, evidence-backed interests, hypotheses, language; unknowns remain unknown.
- history/feed-history.jsonl: one JSON object per edition, edition integer, posts array with id, title, topic, source URLs when known; historical imports may have source verification unknown.
- history/feedback.jsonl: one event per submitted edition/post rating or deep dive, event_id, edition, post_id, rating (interesting/not_interesting/already_knew/null), source, optional note. Null means no rating, not negative. Deduplicate event_id; preserve corrections as new events.
- learning/changelog.md: dated changes and rationale.
Example (synthetic): {"edition":1,"posts":[{"id":1,"title":"Example discovery","topic":"science","sources":[]}]}

## Independent signals and analytics
Feedback events may contain independent signals: read, interesting, already_knew, deep_dive. Legacy rating remains supported. Record explicit corrections, deduplicate by event ID, never infer read from interesting. Unselected signals remain unknown. New edition records may include ui_version and post topic_tags, format, novelty_strategy (familiar/adjacent/exploratory). Unknown historical metadata stays unknown.
Private learning/analytics.json holds derived descriptive summaries. Optional private history/usage-events.jsonl holds event_id, kind, edition, optional post_id, occurred_at and observed_at (ISO offset timestamp or null), time_source, timezone, precision and optional signal counts. Kinds: tracking_enabled, feed_request, next_edition_request, edition_generated, feedback_received, deep_dive_request, signal_click (only if actually measured). No historical timestamp invention. All user state starts empty and stays private.

## Platform metadata (v1.4)
Optional adapter_id, adapter_version and capability summary may accompany edition and feedback records. Do not include secrets or device identifiers. Canonical IDs and signal semantics remain unchanged. Unknown historical fields stay unknown.
