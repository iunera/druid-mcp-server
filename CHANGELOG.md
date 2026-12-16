# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project adheres to Semantic Versioning.

## [2.1.0] - 2026-12-16

### Changed
- **Spring Boot: upgraded from `4.1.1` to `4.2.0`** - Aligned with Spring Framework 7.1 and latest Spring Boot improvements.
- **Spring AI: upgraded from `2.0.2` to `2.1.0`** - Updated to Spring AI 2.1.0 and underlying MCP SDK `2.2.0` (removed outdated explicit `mcp-json-jackson3:2.0.0` pin in favor of transitive `2.2.0`).

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v2.0.3...v2.1.0

## [2.0.3] - 2026-11-19

### Changed
- **Spring AI: upgraded from `2.0.1` to `2.0.2`** - Dependency maintenance and bug fixes.

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v2.0.2...v2.0.3

## [2.0.2] - 2026-11-18

### Security
- **Docker Base Image Patched for Java4Shell (CVE-2026-114938)**: Migrated Docker build and runtime images to `maven:3-amazoncorretto-25` and `amazoncorretto:25-al2023-headless` (`OpenJDK 25.0.5.1+2-LTS`) to address CVE-2026-114938 ("Java4Shell").

## [2.0.1] - 2026-08-31

### Changed
- **Spring Boot: upgraded from `4.1.0` to `4.1.1`** - Latest bug fixes and improvements.
- **Spring AI: upgraded from `2.0.0` to `2.0.1`** - Dependency maintenance and stability updates.

## [2.0.0] - 2026-06-15

### Added
- **SQL Syntax Correction**: Introduced `SqlSyntaxCorrectionService` to automatically validate and normalize SQL queries before sending them to Druid. This feature strips trailing semicolons, resolves case sensitivity, automatically double-quotes unquoted identifiers (table and column names) avoiding SQL keywords, and protects comments, literals, and quoted elements using a placeholder extraction tokenizer. The feature is switchable via `druid.mcp.sql-syntax-correction.enabled` (default `true`) and caches Druid metadata in-memory using Spring Caching (`@Cacheable` and `@CacheEvict`). This feature queries your Druid metadata on startup of the MCP server and periodically.
- **MCP Safety Annotations**: Annotated all server tools with `@McpTool.McpAnnotations` (`readOnlyHint`, `idempotentHint`, `destructiveHint`, `openWorldHint`) to specify execution safety semantics. This prevents MCP clients from showing unnecessary warning prompts for safe, read-only tools (like `getDatasources` or `queryDruidSql`).
- **Renamed and Restructured Spring Profiles**: Introduced shorter, refined Spring profiles to control dynamic tool activation:
  * `query` (Default): Safe, read-only analytical SQL querying.
  * `ops`: Administration, ingestion tasks, supervisors, and compaction; includes `health` profile automatically.
  * `health`: Node status, cluster diagnostics, and functional health doctor checks.
  * `permissions`: Basic security authentication, roles, and user assignment management.

### Changed
- **Spring Boot: upgraded to 4.1.0** - Modularized testing support, updated configuration defaults.
- **Spring AI: upgraded to 2.0.0** - Consolidated Model Context Protocol (MCP) server support, migrated annotations to standard core `org.springframework.ai.mcp.annotation.*` packages.
- **Jackson 3 Integration**: Migrated JSON mapping from Jackson 2 to Jackson 3 (`tools.jackson.*`), using `JsonMapper` and updating the underlying MCP SDK to `mcp-json-jackson3`.
- **Basic Security Activation**: Relocated basic security configurations. Removed the global `druid.extension.druid-basic-security.enabled` configuration property.
- **Conditional Tool Activation**: Basic security tools (`SecurityTools` and `SecurityRepository`) are now conditionally activated only when the `permissions` profile is active AND the Coordinator URL (`druid.coordinator.url`) is set.
- **Client Splitting**: Separated the Router and Coordinator rest clients into `DruidRouterRestClientConfig` and `DruidCoordinatorRestClientConfig` classes. The Coordinator rest client is now conditionally initialized only when a coordinator URL is configured.
- **Cleaned Annotations**: Removed fully qualified annotation naming for `@Profile` and `@ConditionalOnExpression` across basic security files to utilize clean, standard Java import statements.

### Breaking Change
- **druid.mcp.readonly.enabled** is not implemented anymore. Rather use the `query` and `health` profiles. 

## [1.8.0] - 2026-03-03

### Added
- Added custom Druid health monitoring and actuator support for enhanced observability.

### Changed
- Simplified `listDatasources` tool by removing `UsageTools`.

### Removed
- Removed file-based logging configuration from all YAML files.

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.7.0...v1.8.0

## [1.7.0] - 2025-11-24

### Changed
- **Spring AI: upgraded from `1.1.0` to `1.1.2`** - Minor bug fixes and improvements.
- MCP SDK: upgraded from `0.13.1` to `0.16.0` - Enhanced Model Context Protocol support with improved client compatibility and protocol compliance

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.6.0...v1.7.0

## [1.6.0] - 2025-11-17

### Changed
- **Spring AI: upgraded from `1.1.0-M4` to `1.1.0` (GA Release)** - Production-ready release with stable APIs and enhanced MCP server capabilities
- Spring Boot: upgraded from `3.5.6` to `3.5.7` - Latest bug fixes and improvements
- MCP SDK: upgraded from `0.13.1` to `0.16.0` - Enhanced Model Context Protocol support with improved client compatibility and protocol compliance

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.5.2...v1.6.0

## [1.5.2] - 2025-11-05

### Changed
- Dependency refreshes.
- Spring AI: upgraded `spring.ai` from `1.1.0-M3` to `1.1.0-M4`
- Updated MCP SDK to `0.15.0`: unified request context API, improved autoconfiguration for MCP tool initialization, and fixed tool callback provider injection issues.
- Dockerfile improvements and healthcheck fix:
  - Reworked to a multi-stage build with a dedicated `deps` stage to cache Maven dependencies and reuse the local repository, reducing image build time.
  - Upgraded base build/runtime images to Eclipse Temurin 25.
  - Switched the container healthcheck to use `nc -z localhost 8080` (netcat) instead of `curl`. 

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.5.1...v1.5.2

## [1.5.1] - 2025-10-15

### Fix
- Versioning and MCP Registry publish

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.5.0...v1.5.1


## [1.5.0] - 2025-10-10

### Breaking Change
`Streamable HTTP` is now to be configured by setting `SPRING_PROFILES_ACTIVE=http`

### Added
- Added failsafe methods to `SecurityRepository` to prevent modification or deletion of critical "admin" and "druid_system" roles and users, and to disallow password changes for the "druid_system" user, ensuring their immutability.
- Introduced a new feedback tool to gather community input on `druid-mcp-server` usage and prioritize future feature development.
- Implemented anonymous metrics for product enhancement. Opt-out is available via `druid.mcp.metrics.enabled` property.
- Introduced two Spring profiles with dedicated configs: `stdio` (default) via `application-stdio.yaml` and `http` (SSE/HTTP) via `application-http.yaml`.
- Updated to Spring AI 1.1.0-M3.

### Changed
- Set `stdio` as the default Spring profile (non-web, STDIO transport).

## [1.4.0] - 2025-10-02

### Added
- Introduced basic-security components to support Apache Druid basic authentication and authorization modification via MCP
- Added support for toggling server Druid Basic Security Tools on/off with `DRUID_EXTENSION_DRUID_BASIC_SECURITY_ENABLED`
- Expanded test coverage for basic-security flows and readonly interactions.
- Prepared CI/CD release workflows and documentation updates for the 1.4.0 release.

### Notes
- This release adds foundational basic-security tooling and read-only controls; deployments should verify environment variables (DRUID_ROUTER_URL, DRUID_AUTH_USERNAME/DRUID_AUTH_PASSWORD) and enable security features as required.
- DRUID_COORDINATOR_URL needs to be configured to use the Druid Basic Security Tools

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.3.0...v1.4.0

## [1.3.0] - 2025-09-26

### Breaking Change
Configurable Environment Variable `DRUID_MCP_READONLY` is now `DRUID_MCP_READONLY_ENABLED`

### Added
- Introduced OAuth2 security for authenticating clients.
- Migrated configuration from `application.properties` to `application.yaml`.
- MCP Inspection Cli examples 

### Changed
- Refactored Druid configuration classes.

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.2.2...v1.3.0

## [1.2.2] - 2025-09-24

Release version 1.2.2

MCP protocol version 2025-06-18 support

What's Changed
- Add druid-mcp-server to Github MCP registry
- Update spring-ai 1.1.0-M2

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.2.1...v1.2.2

## [1.2.1] - 2025-09-23

Release version 1.2.1

Changes
- Label Dockerimage for Github MCP registry
- Spring Boot 3.5.6
- 

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.2.0...v1.2.1

## [1.2.0] - 2025-09-19

Release version 1.2.0

Changes
- Introduce Readonly Mode

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.1.0...v1.2.0

## [1.1.0] - 2025-09-18

Release version 1.1.0

Changes
- Partially support 2025-06-18 incl. Streamable HTTP
- Update spring-ai 1.1.0-M1


Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.0.1...v1.1.0

## [1.0.1] - 2025-07-08

Release version 1.0.1

Changes
- Automated release from pom.xml version 1.0.1

Full Changelog: https://github.com/iunera/druid-mcp-server/compare/v1.0.0...v1.0.1

## [1.0.0] - 2025-07-08

Release version 1.0.0

Changes
- Initial public release

---

[2.1.0]: https://github.com/iunera/druid-mcp-server/compare/v2.0.3...v2.1.0
[2.0.3]: https://github.com/iunera/druid-mcp-server/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/iunera/druid-mcp-server/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/iunera/druid-mcp-server/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/iunera/druid-mcp-server/compare/v1.8.0...v2.0.0
[1.8.0]: https://github.com/iunera/druid-mcp-server/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/iunera/druid-mcp-server/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/iunera/druid-mcp-server/compare/v1.5.2...v1.6.0
[1.5.2]: https://github.com/iunera/druid-mcp-server/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/iunera/druid-mcp-server/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/iunera/druid-mcp-server/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/iunera/druid-mcp-server/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/iunera/druid-mcp-server/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/iunera/druid-mcp-server/releases/tag/v1.2.2
[1.2.1]: https://github.com/iunera/druid-mcp-server/releases/tag/v1.2.1
[1.2.0]: https://github.com/iunera/druid-mcp-server/releases/tag/v1.2.0
[1.1.0]: https://github.com/iunera/druid-mcp-server/releases/tag/v1.1.0
[1.0.1]: https://github.com/iunera/druid-mcp-server/releases/tag/v1.0.1
[1.0.0]: https://github.com/iunera/druid-mcp-server/releases/tag/v1.0.0
