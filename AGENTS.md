# Development guidance

For coordinated KITTY Express planning and implementation review, read [the joint roadmap](docs/kitty-express-joint-roadmap.md) and [master roadmap](docs/express-roadmap.md). No new joint implementation before owner acceptance of the J0 prerequisite baseline; preserve independent native libraries and qualify native KITTY as the principal product and SE2 as a separate protocol track, using KITTY experimentally as an AG-UI consumer without a required production transport. The coordinated implementation still awaits owner start approval.

Respect the project's existing documentation and scope; follow the [AROS SDK workflow](https://github.com/JJDSNT/aros-sdk/blob/main/WORKFLOW.md) when using shared workspaces.

## Endianness independence (required)

Follow the [shared endianness policy](https://github.com/JJDSNT/aros-sdk/blob/main/POLICY.md#7-endianness-independence). Design portable code for both little-endian and big-endian targets; never implicitly depend on host byte order. Use explicit format/protocol conversions at binary boundaries, preserving existing native ABI semantics. Do not infer big-endian runtime qualification from cross-compilation or host tests.

Design/research audit: record findings against existing design and proposed dependencies before implementation selection; leave retrospective code audit pending until relevant implementation exists. This is not implementation authorization.

Audit focus: suite integration contracts, cross-project binary/wire representations and dependency qualification evidence; do not centralize project-specific corrections. Record exact revisions, configurations, findings, corrective actions, byte-vector/interoperability tests and actual LE/BE qualification or blockers. Preserve approved priorities and Express scope.
