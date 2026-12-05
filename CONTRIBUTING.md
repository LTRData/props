# Contributing to shared property sheets

Read [AGENTS.md](AGENTS.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). A small property change can alter binaries built by multiple independent consumers.

## Scope and compatibility

Describe the consumer problem, sheet, affected project configurations, intended architecture, toolset/SDK/CRT and operating-system compatibility requirement. Identify known importers and whether the change belongs in a shared sheet or a consumer-local configuration.

Preserve established property and metadata inheritance, import order, conditional logic, path conventions and post-build behavior unless an intentional change is explained. Follow existing XML style and encoding. Avoid unrelated formatting, broad path rewrites or consolidation of historical configurations.

Historical security-related options are compatibility exceptions. Explain the necessity and implications of a change to buffer security checks, exception handling, manifest generation, default libraries or output metadata. Do not relax modern build protections or warning policies to fix a legacy or unrelated consumer. Do not silently drop old targets or claim new support from the sheet name alone.

For compatibility claims, reference applicable compiler/linker/SDK documentation, target versions and observed results. Distinguish documented behavior from assumptions and unverified historical behavior.

## Validation

Review the XML and evaluate the actual affected consumer configurations. Compare before/after compiler, linker and post-build settings; verify resolved dependencies and architecture. Build relevant consumers and test runtime behavior where the change depends on it. Use isolated environments for historical operating systems.

Report exact commands, revisions, tools, warnings/errors, output metadata and any unavailable configurations. XML well-formedness, preprocessing or one successful build is not sufficient evidence for every configuration. Do not suppress new warnings or weaken validation to obtain a pass.

## Licensing and pull requests

Preserve the [MIT license](LICENSE). Do not add proprietary SDK files, prebuilt libraries, signing material or other external code without an explicit provenance and redistribution review.

Keep the PR focused and link affected consumer changes where needed. Explain whether configurations require coordinated updates and their ordering. Maintain existing signing and publishing boundaries; maintainers decide releases and merges. Development validation should not require private signing credentials.
