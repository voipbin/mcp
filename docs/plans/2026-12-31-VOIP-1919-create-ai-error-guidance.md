# VOIP-1919: create_ai error guidance

## Analysis

- `create_ai` (`src/voipbin_mcp/tools/ais.py`) says an unsupported `engine_model`, `tts_type` or `stt_type`
  returns a 500 with no indication of the field, and tells the caller to treat a 500 as a rejected argument.
- `engine_model` already returns 400 `INVALID_ENGINE_MODEL`
  (`bin-ai-manager/pkg/aihandler/chatbot.go`), so the text is wrong today.
- `tts_type` and `stt_type` are still untyped errors (500) on the server's main branch. The server part of
  VOIP-1919 turns them into a 400 that identifies the field. This change must merge only after that is deployed.
- `client.py` already puts the server's `error.message` and `reason` into the tool error, so no client change is needed.
- Left alone, the text would make an AI client read a real server fault as a bad argument.
- The sentence appears only in the tool docstring and the two tests that pin it
  (`tests/test_tools_contract.py`, `tests/golden_docstrings.json`). README and docs do not state it.
  The 500 handling in `phone/session.py` and `SOURCE_LOOKUP_FAILED` in `tools/messages.py` belong to other APIs.
