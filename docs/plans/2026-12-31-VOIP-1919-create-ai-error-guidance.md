# VOIP-1919: create_ai error guidance

## Analysis

Describes the code and tests as they were before this change.

- `create_ai` (`src/voipbin_mcp/tools/ais.py`) says an unsupported `engine_model`, `tts_type` or `stt_type`
  returns a 500 with no indication of the field, and tells the caller to treat a 500 as a rejected argument.
- `engine_model` already returns 400 `INVALID_ENGINE_MODEL`
  (`bin-ai-manager/pkg/aihandler/chatbot.go`), so the text is wrong today.
- `tts_type` and `stt_type` are still untyped errors (500) on the server's main branch. The server part of
  VOIP-1919 turns them into a 400 that identifies the field. This change must merge only after that is deployed.
- `client.py` already puts the server's `error.message` and `reason` into the tool error, so no client change is needed.
- Left alone, the text would make an AI client read a real server fault as a bad argument.
- The sentence appears in the tool docstring and is pinned in three places: the `ais.create_ai` entry of
  `PINNED_CLAIMS` and `test_create_ai_says_an_unsupported_value_is_a_500` in
  `tests/test_tools_contract.py` (whose `never=` bans "400 naming the field"), and
  `tests/golden_docstrings.json`. README and docs do not state it.
  The 500 handling in `phone/session.py` and `SOURCE_LOOKUP_FAILED` in `tools/messages.py` belong to other APIs.

### Seen, not changed here

This change is limited to what the tool says about rejected values. The statements below are wrong
independently of the status code and need their own change:

- The `engine_model` argument text says the server validates the vendor prefix. That holds for
  `openai.`, `gemini.` and `grok.` (and the form-checked `openrouter.` and `customendpoint.` values), but
  other vendors such as `anthropic.` are matched against a model list
  (`bin-ai-manager/models/ai/resolve.go`), which does not contain the `anthropic.claude-3-5-sonnet` example.
- The `engine_key` text (tool and `README.md`) says the value is returned in API responses. The server
  returns only `has_engine_key` (`bin-ai-manager/models/ai/webhook.go`).
- The `tts_type` and `stt_type` examples include values the server stores but which do not work in a voice call
  (`bin-openapi-manager/openapi/openapi.yaml`: only `elevenlabs`, `cartesia`, `google` for TTS and
  `deepgram`, `google` for STT work).
- `README.md` also says to pass an environment variable reference as `engine_key`; nothing expands it.

## Design

Replace the second and third sentences of the `create_ai` summary paragraph. New paragraph:

> Provider lists change as vendors are added, so the values below are examples rather than the complete set.
> An engine_model, tts_type or stt_type the server does not accept is rejected with a 400 error whose message
> says which field was wrong. Correct that value before calling again, and do not retry it unchanged.

- "does not accept", not "unsupported": some accepted TTS and STT values do not work in a call (below).
- No `reason` names: the ones for `tts_type` and `stt_type` are not fixed yet, and the client shows them anyway.
- No sentence about 500. Once rejections are 400, a 500 is an ordinary server fault and needs no special rule.
- "message says which field" holds for `engine_model` today (`invalid engine_model: ...`) and is the server
  contract for the other two. Before merge, the public `POST /ais` response for a bad `tts_type` and for a bad
  `stt_type` must be a 400 whose `error.message` contains that field name.
- Tests keep two layers: exact-text pin plus golden file, and a direction test that rejects reversed wording
  (any 500, "no indication of which field", "400 is transient", "retry it unchanged after").
- No runtime code, client, version or release change.

## Implementation plan

1. `tests/test_tools_contract.py` first:
   - `PINNED_CLAIMS` entry `ais.create_ai` (error guidance): text becomes exactly the two new sentences
     ("An engine_model ... do not retry it unchanged."). Reference becomes
     `bin-ai-manager/pkg/aihandler/chatbot.go` with the current lines of the three rejections.
     A comment notes that the typed 400 for `tts_type` and `stt_type` was not on the server's main branch
     when written, so the cited lines do not verify it for those two.
   - Rename the direction test to `test_create_ai_says_a_rejected_value_is_a_400`, rewrite its comment.
     `says`: "rejected with a 400 error whose message says which field was wrong",
     "do not retry it unchanged".
     `never`: "500", "no indication of which field", "400 is transient", "retry it unchanged after".
   - Run: the pin and direction checks must fail against the old docstring (golden still passes here).
2. `src/voipbin_mcp/tools/ais.py`: replace the two sentences. The golden check must now fail.
3. `python scripts/update_golden_docstrings.py`; the diff must touch only the `create_ai` line.

Verify:
- full `pytest tests/`, `ruff check --select E4,E7,E9,F .`, `uv lock --check`, `scripts/fault_matrix.py`;
- pin references resolve with `VOIPBIN_MONOREPO` set;
- on a scratch copy, with pin and golden updated to match, mutants that replace the new sentences with
  reversed ones (a 500, "does not say which field", "retry it unchanged") still fail the direction test.
  Appended retractions are caught only by the exact pin and golden file.
- `uv.lock`, version and runtime code unchanged.
