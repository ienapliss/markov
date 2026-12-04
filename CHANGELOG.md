# Changelog

All notable changes to this project will be listed here.

## [0.4.2] - 2026-12-04

### Fixed
- **Openai chat/completion Stremaing**: Stop spinner from wiping out last printed line

## [0.4.1] - 2026-11-01

### Fixed
- Oauth 2 for MCP: accept access tokens with non-RFC 6750 characters

## [0.4.0] - 2026-11-01

### Added
- **OAuth 2 for MCP**: Added support for OAuth 2 authentication in the Model Context Protocol (MCP).

### Fixed
- **Opencode Providers**: Ensured the `x-opencode-session` header is sent correctly for opencode providers.
- **STT Shortcuts**: Updated recording shortcut to `Ctrl+Alt+R`.

## [0.3.0] - 2026-10-25

### Added
- **STT Support**: Added Speech-to-Text support via `sox` and `whisper`.

### Fixed
- **MCP Improvements**: Improved MCP support with persistent HTTP session IDs, better logging, and robust SIGPIPE handling.
- **Security**: Hardened against malicious model output.

## [0.2.0] - 2026-10-16

### Added
- **MCP Support**: Integrated basic support for the Model Context Protocol (MCP).
- **User-defined Curl Args**: Added the ability to pass custom `curl` arguments to the harness.
- **Enhanced Prompt Templates**: Introduced `$@` support to handle remaining text in templates and improved argument parsing security by replacing `eval`.

### Fixed
- **Stream Compatibility**: Expanded provider support for correctly parsing streaming responses.
- **Subtask Verbosity**: Reduced the output noise from subtasks to improve overall response clarity.

## [0.1.0] - 2026-10-06
- Initial release.
