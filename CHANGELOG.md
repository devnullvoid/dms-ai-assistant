# Changelog

All notable changes to the AI Assistant plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.9.1] - 2026-12-06

### Changed

- Replace deprecated Dank widget wrappers with their current DMS equivalents (#15). Requires DMS 2.0.0 or newer.

## [1.9.0] - 2026-11-15

### Added

- Named model presets per provider, seeded with a Default preset from existing settings (#10). Presets share the provider's credentials and endpoint.
- Save as preset, update, duplicate, rename, and confirmed deletion in Settings. The chat header selects presets and shows the active model; Custom opens the existing model editor.
- Per-conversation preset selection and optional custom overrides. Settings experiments remain Custom until explicitly saved; updating a preset updates following tabs while preserving deliberate overrides.

### Changed

- Removing a preset moves affected tabs to the default preset without deleting messages or drafts. The first preset remains available as the fallback.
- Preset changes are blocked during responses. Provider-specific generation options, including Gemini web search and Inception reasoning settings, are included in presets and outgoing requests.

## [1.8.0] - 2026-11-15

### Added

- Conversation tabs inspired by DMS Notepad, with a horizontally scrolling tab strip, a New chat button, double-click renaming, and confirmed closing (#10).
- Separate message histories and unsent drafts for each tab, persistent active-tab selection, and automatic titles from the first prompt. Each provider endpoint retains its own tab group; model switching stays in the current conversation.

### Changed

- New chat and Ctrl+N create a tab without clearing the current conversation. More → Clear current chat remains available for clearing only the active tab.
- Saved conversations use session format v4. Existing provider histories are backed up and migrate automatically; older per-model histories are preserved as separate tabs. Invalid or unsupported history files are left untouched.
- Tab changes are blocked while a response is running; stop the response before switching conversations.
- Close/clear confirmations use an opaque surface and dimmed backdrop. Overflowing tab strips have left/right scroll buttons outside the scrolling content.

## [1.7.2] - 2026-11-15

### Fixed

- Keep API key drafts intact during settings reloads and add an explicit Save key action. Saved credentials now take precedence over stale session keys when Remember API Key is enabled.
- Scope in-memory keys to each provider; preserve edited keys when changing storage mode and remove the saved copy when switching to session-only use.

### Added

- Clear current chat in the More menu, with confirmation and protection against clearing during a streaming response. Other provider conversations are preserved.

## [1.7.1] - 2026-10-14

### Fixed

- Preserve manual chat scrolling during streaming, final markdown layout, and message-height changes (#14). Queued automatic scrolling now respects wheel, touchpad, and scrollbar navigation; following resumes when the user returns to the bottom.

## [1.7.0] - 2026-07-19

### Added

- Capability-aware model discovery for OpenAI, Anthropic, Gemini, Inception, Ollama, and compatible custom endpoints, with manual model ID fallback

### Changed

- Chat history is now shared across model switches within the same provider endpoint; existing per-model histories are migrated using the selected or most recently active conversation

### Fixed

- First-party OpenAI requests no longer send the unsupported `temperature` parameter, enabling current GPT reasoning models while retaining temperature for other providers

## [1.6.1] - 2026-07-18

### Added

- **Inception** / Mercury 2: [API parameters](https://docs.inceptionlabs.ai/get-started/api-parameters) in settings (`reasoning_effort`, `reasoning_summary`, `reasoning_summary_wait`). Temperature clamped 0.5–1.0 per docs
- **Ollama provider** with default local endpoint, installed-model discovery, and a model switcher in the main chat header
- **Gemini Google Search grounding** toggle in settings for web-grounded responses

### Fixed

- Gemini streaming responses no longer finalize early when search-grounded streaming emits usage metadata before visible text
- OpenAI chat requests now use `max_completion_tokens`, fixing HTTP 400 errors with current GPT models (#12)

## [1.4.0] - 2026-03-01

### Changed

- Replaced custom markdown parser with [marked.js v1.2.9](https://github.com/markedjs/marked) (MIT License), inlined as a self-contained UMD bundle with a Qt Rich Text-compatible custom renderer
- Proper handling of all standard GFM constructs: nested lists, loose list items, setext headings, link definitions, strikethrough, task lists, and more

### Fixed

- Code blocks and blockquotes inside ordered list items no longer cause numbering to reset; code block tables are hoisted outside `<li>` elements using `<ol start="N">` segments to avoid Qt list-item indentation
- Code block content indentation from being inside a list item is now correctly stripped by marked's built-in fence indentation compensation

## [1.3.3] - 2026-03-01

### Fixed

- Ordered list numbering no longer resets to 1 when a code block, table, or blockquote appears between list items; uses `<ol start="N">` segments to preserve numbering
- Blockquotes inside ordered list items now render correctly instead of appearing as literal `&gt;` text
- Code blocks inside list items no longer display with the list's indentation; common leading whitespace is stripped before rendering
- Chat view now automatically scrolls to the bottom when a response finishes streaming and markdown is rendered

## [1.3.2] - 2026-02-28

### Fixed

- Robust markdown placeholder system to prevent rendering issues with inline code and other elements
- Inline code styling refined to use CSS padding instead of non-breaking spaces
- Improved restoration logic for protected markdown blocks to ensure perfect HTML output

## [1.3.1] - 2026-02-28

### Added

- Copy button for code blocks to easily copy snippets to clipboard (fixes #5)
- Visual feedback hint ("Copied to clipboard") when copying text or code

### Fixed

- Code block layout issues including extra spacing, horizontal overflow, and background gaps
- Settings panel sizing issues by providing implicit dimensions (fixes #3)
- Bug where long code lines could break the message bubble structure

## [1.3.0] - 2026-02-28

### Added

- Per-provider settings profiles via new `providers` persisted object, so switching providers loads each provider's own endpoint/model/token settings
- New chat confirmation dialog when history exists
- Privacy note based on the AI service provider (remote vs. local)
- Temporary hint system for better user feedback
- Message regeneration for specific assistant messages
- Redesigned composer with improved layout and icon buttons

### Changed

- Provider switch in settings now immediately swaps to that provider's saved profile instead of reusing the previous provider's configuration
- Composer layout optimized for better space usage and readability

### Fixed

- Requests using stale custom endpoint/model settings after switching provider from the dropdown
- Chat history being cleared when switching providers (history is now retained per provider configuration)
- Gemini requests failing with HTTP 400 due to unsupported `stream` field in request body
- Gemini responses rendering empty in UI by enabling SSE mode and handling array-shaped streamed/final payloads

## [1.2.0] - 2026-02-24

### Added

- Enter key now sends messages (Shift+Enter inserts newline) - issue #6
- Regenerate button on assistant messages (appears on hover) - issue #6

### Changed

- Send/Stop buttons are now icon-only (40x40) with tooltips - issue #6
- Improved Gemini streaming finalization to handle `usageMetadata` end-of-stream signal

## [1.1.3] - 2026-02-21

### Fixed

- Settings dropdown becoming non-interactive after toggling the plugin off/on from DMS settings while the settings panel was open

## [1.1.2] - 2026-02-18

### Fixed

- Provider dropdown in the settings panel becoming non-interactive after closing and reopening the panel without restarting DMS

## [1.1.1] - 2026-02-12

### Fixed

- Streaming responses appearing empty due to `curl --compressed` interfering with `StdioCollector` stdout capture

## [1.1.0] - 2026-01-17

### Added

- Table rendering support in markdown with borders and proper cell alignment
- Task list rendering with checkbox symbols (☑ for checked, ☐ for unchecked)
- Strikethrough text support (`~~text~~` syntax)
- Code block language labels (displays language identifier above code blocks)

### Fixed

- Header spacing issues - now use CSS margins for consistent spacing
- Code block background gaps with proper margin application
- Settings panel sliders showing duplicate values on hover (e.g., "51205120" instead of "5120")
- Regex backreferences in HTML cleanup causing headers to not render properly
- Inconsistent spacing between markdown elements throughout rendered content
- Code block language labels now use padding instead of margin to eliminate gaps

### Changed

- Slider values now display in setting labels instead of tooltips for always-visible feedback
- Updated markdown2html.js header comment to accurately describe supported features

## [1.0.0] - 2026-01-16

### Added

- Initial release of AI Assistant plugin
- Support for multiple AI providers (OpenAI, Anthropic, Gemini, Custom)
- Streaming response support with real-time rendering
- Markdown rendering with headers, bold, italic, code blocks, links, blockquotes
- Persistent chat history across sessions
- Flexible API key management (stored, environment variable, session-only)
- Configurable model parameters (temperature, max tokens)
- Monospace font toggle for technical discussions
- Message retry functionality
- Copy last assistant response to clipboard
- Chat history clearing
- Comprehensive settings panel with live updates

### Fixed

- Settings persistence bug where configuration wouldn't load after restart
- Race condition with pluginId initialization
- Whitespace handling in text input fields

[Unreleased]: https://github.com/devnullvoid/dms-ai-assistant/compare/v1.1.3...HEAD
[1.1.3]: https://github.com/devnullvoid/dms-ai-assistant/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/devnullvoid/dms-ai-assistant/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/devnullvoid/dms-ai-assistant/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/devnullvoid/dms-ai-assistant/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/devnullvoid/dms-ai-assistant/releases/tag/v1.0.0
