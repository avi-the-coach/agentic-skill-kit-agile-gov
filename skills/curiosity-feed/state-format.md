# Portable state contract
Private paths (relative to skill directory):
- origin.json: schema_version, repository, path, baseline_commit.
- profile/preferences.json: schema_version, explicit preferences, evidence-backed interests, hypotheses, language; unknowns remain unknown.
- history/feed-history.jsonl: one JSON object per edition, edition integer, posts array with id, title, topic, source URLs when known; historical imports may have source verification unknown.
- history/feedback.jsonl: one event per submitted edition/post rating or deep dive, event_id, edition, post_id, rating (interesting/not_interesting/already_knew/null), source, optional note. Null means no rating, not negative. Deduplicate event_id; preserve corrections as new events.
- learning/changelog.md: dated changes and rationale.
Example (synthetic): {"edition":1,"posts":[{"id":1,"title":"Example discovery","topic":"science","sources":[]}]}
