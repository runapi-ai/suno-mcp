# Changelog

## [v0.5.0](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.5.0) - 2026-11-30

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.
- Make the Suno add-samples start_seconds argument optional and default it to 0 seconds in the Suno MCP server.
- Synchronize the generated Suno MCP contract ordering with the exported contract.
- Synchronize the generated Suno MCP contract ordering with the exported contract.
- Regenerate the Suno MCP server contract and metadata for the V6 model family (`suno-v6`, `suno-v6-mini`, `suno-v6-wild`), enabling `suno-v6` across all supported Suno actions.


## [v0.4.2](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.4.2) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.4.1](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.4.1) - 2026-10-15

### Fixed
- Generate historical task lookup routes independently of callable model metadata.


## [v0.4.0](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.4.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.


## [v0.3.8](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.8) - 2026-09-29

### Fixed
- Document the 200-character limit on the generate_lyrics prompt and on negative_tags in the Suno MCP contract.


## [v0.3.7](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.7) - 2026-09-28

### Added
- Document remaster_audio's optional variation_category and updated source constraints in the Suno MCP contract.


## [v0.3.6](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.6) - 2026-09-16

### Added
- Add Suno V6 model variants and supported operations to the Suno MCP server.
- Expose persona, voice, style-expansion, timestamped-lyrics, audio-export, music-visualization, and music-from-sample tools, one per capability.

### Changed
- Expose the canonical Voice handle only on the supported Suno V5.5 music request shape.
- Report each Suno capability once, using the provider-neutral resource request shape instead of the legacy operation shape it replaces.


## [v0.3.5](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.5) - 2026-09-09

### Added
- Expose the generate_persona tool and the complete Style Persona workflow for supported music operations.


## [v0.3.4](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.4) - 2026-09-07

### Fixed
- Add optional prompt input for Suno add samples requests.


## [v0.3.3](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.3) - 2026-09-04

### Changed
- Add length limits for prompt, lyrics, style, title and range limits for style_weight, weirdness_constraint, audio_weight across Suno endpoints.


## [v0.3.2](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.2) - 2026-08-21

### Fixed
- Reject Suno text-to-music auto_lyrics prompts longer than 3000 characters before creating a task.


## [v0.3.1](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.1) - 2026-08-17

### Fixed
- Reject Suno text-to-music auto_lyrics prompts longer than 3000 characters before creating a task.


## [v0.3.0](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.3.0) - 2026-08-10

### Added
- Add a Suno music inspiration tool accepting one to four audio URLs.


## [v0.2.7](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.7) - 2026-08-07

### Fixed
- Validate the 10 to 360 second duration range and reject duration or style controls that the selected model or vocal mode cannot honor.


## [v0.2.6](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.6) - 2026-08-06

### Added
- Expose tools for stitching audio, remastering audio, and adding samples from a selected time range.


## [v0.2.5](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.5) - 2026-07-31

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.2.4](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.4) - 2026-07-28

### Fixed
- Validate the required parameter mode before sending extend music requests.
- Correct generated pricing metadata so Suno tools use the current published price schedules.


## [v0.2.3](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.3) - 2026-07-28

### Fixed
- Keep generated Suno MCP server files synchronized with the current release artifact.


## [v0.2.2](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.2) - 2026-07-23

### Changed
- Refresh the generated pricing snapshot with the reviewed Suno generation prices.


## [v0.2.1](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.1) - 2026-07-22

### Changed
- Refresh the generated pricing snapshot after the reviewed Suno generation pricing change.
- Refresh embedded pricing data for basic and full stem separation tools.


## [v0.2.0](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.2.0) - 2026-07-21

### Added
- Add lyrics generation query and lyric blending tools with contract validation and pricing lookup.


## [v0.1.10](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.10) - 2026-07-20

### Added
- Add advanced stem separation parameters, validation, and response metadata to the Suno MCP server.

### Fixed
- Enforce the two-item upload URL requirement for Create Mashup tools.


## [v0.1.9](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.9) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.8](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.8) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.7](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.7) - 2026-07-08

### Changed
- Publish the v0.1.7 Suno MCP package.

## [v0.1.6](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.6) - 2026-06-24

### Changed
- Publish MCP server v0.1.6.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.5](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.5) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Suno MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.4](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.3](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Suno so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.2](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.2) - 2026-06-23

### Added
- `generate_lyrics` tool (lyrics generation), now fully working via mcp-core 0.1.1 no-model endpoint support.

### Note
- Supersedes 0.1.1, which shipped `generate_lyrics` against an older core where task creation failed.

## [v0.1.0](https://github.com/runapi-ai/suno-mcp/releases/tag/v0.1.0) - 2026-06-23

### RunAPI Suno MCP Server v0.1.0

First release. An MCP server for the Suno music model line: create music generation tasks, poll task status, and check pricing with a single RunAPI API key.

Install: `npx @runapi.ai/suno-mcp`
