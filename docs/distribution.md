# Distribution (proposed)

Package the four independent libraries and selected optional tools/services without duplicating their source. Candidate profiles: Lite (remote inference, bounded agents, MCP and workflows where qualified); Standard (adds qualified local inference and optional Flow Studio/NodeGraph); Full (adds qualified backends and optional distributed services). Profiles describe intent, not current platform support. AROS m68k is a candidate for lightweight remote use; i386, x86-64 and ARM require independent qualification.

Packages include manifest, binaries, public headers/SDK where applicable, documentation, licenses/notices, checksums and sample configuration. Optional aros-nodegraph remains independently maintained. No mandatory cloud credentials, model downloads, daemon startup or network exposure. Installation must detect target ABI, dependencies and conflicts, preserve user configuration, support upgrade/uninstall and documented rollback; do not overwrite unrelated system files. Evaluate native AROS installation conventions before selecting format or paths.

SDK aggregation must preserve component ownership and versioned headers; avoid a mandatory sapience.library. Proposed directories distribution/, installer/, sdk/, config/, scripts/ and examples/ are future implementation locations, not existing deliverables.
