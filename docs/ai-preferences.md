# Native AI Preferences — research and application proposal

Status: deferred research / candidate suite application, 2026-12-18. Working name: AI Preferences. This proposal preserves existing KITTY/Voice Express and other component priorities; no implementation, new repository, system-wide daemon, library, ABI, storage schema or name is approved here.

## Research and design references

- [Home Assistant Assist architecture](https://contributors.home-assistant.io/architecture/platform/voice/) and [local pipeline setup](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/): independent wake/STT/conversation/TTS engines selected into a profile. [openWakeWord integration](https://github.com/home-assistant/apps/blob/master/openwakeword/DOCS.md) illustrates importing compatible wake models, selecting them and adjusting detection settings. Do not infer universal support for custom wake words on every device.
- [openWakeWord](https://github.com/dscripka/openWakeWord): custom phrase training and verifier candidates; assess quality and Portuguese support independently. Use the existing W7 enrollment/direct-import versus actual training distinction rather than assume a few recordings train a robust detector.
- [Apple Personal Voice](https://support.apple.com/en-euro/guide/mac-help/mchldfd72333/27/mac/27) and [personal voice authorization](https://developer.apple.com/documentation/avfaudio/avspeechsynthesisvoice/traits/ispersonalvoice): guided recording, preparation, management/deletion and application permission are useful UX precedents. These are references, not an Apple UI reproduction or an assertion that AROS already has equivalent isolation.
- [Coqui TTS cloning](https://coqui-tts.readthedocs.io/en/latest/cloning.html): distinguish predefined speaker selection, compatible reference-conditioned synthesis and reusable cloned voice artifacts. No engine or model license is selected.
- [Amiga preferences convention](https://wiki.amigaos.net/wiki/Configuring_Workbench_and_AmigaOS) and [ENV/ENVARC model](https://wiki.amigaos.net/wiki/Preferences): Test, Use, Save and Cancel are precedents for native preference editing. AROS has its native [Zune PrefsEditor implementation](https://github.com/aros-development-team/AROS/blob/61f992d572edb158001a1d665872ce19d2a39ea8/workbench/classes/zune/prefseditor/prefseditor.c) and existing [ENV:SYS/ENVARC:SYS preference users](https://github.com/aros-development-team/AROS/blob/61f992d572edb158001a1d665872ce19d2a39ea8/workbench/devs/ipp/fp_prefs.c). Audit the actual pinned APIs and conventions before choosing a class or storage path; these references are not a port or qualification.

## Purpose and application boundary

A native preferences application would let users configure and test AI capabilities independently of individual consumers, without knowing model formats, embeddings or runtime internals. Prefer studying a Zune/MUI preferences editor consistent with AROS; standalone application versus Prefs drawer integration or separate advanced tools remains open. Native UI is primary; a headless/CLI equivalent for profile validation, selection and testing is desirable. Do not mandate AG-UI/A2UI, HTTP, browser, Agents, MCP or a central Sapience runtime for settings.

| Owner | Responsibility |
| --- | --- |
| AI Preferences (candidate) | Edit, validate, test and explicitly apply/save declarative profiles; guide enrollment and preparation through qualified providers; show actual capabilities and errors. |
| Inference | Backend/model compatibility, resource policy, execution and effective placement. |
| Voice | Capture, wake detection, STT/TTS, vocal identity conditioning, profile semantics and acoustic lifecycle. |
| Visual (candidate) | Future visual capability profiles and provider-specific settings; see Inference architecture. |
| Passarela | Optional model acquisition, verified artifacts, catalog and location/lease management; launch or link its existing UI rather than duplicate its catalog. Direct MODELS: loading remains available. |
| Training/preparation tools | Optional training, conversion and adaptation jobs, status and result validation. May be separate native or host-side tools; the editor is not the training engine. |
| Agents | Agent-specific policy, cognition, identity, skills and authorization; select eligible profiles without owning a second voice runtime or granting itself permissions. |
| KITTY / other consumers | Product UI and local/session preferences, visible capture controls and consent. Consume shared profiles optionally; no dependency on this editor at runtime. |

A preferences editor may invoke a preview or bounded enrollment operation directly through the relevant provider, independently of an agent. Preserve standalone provider use and existing KITTY settings; the first Express delivery must not wait for a shared control panel. Reuse provider-level profile contracts and existing native tests before factoring out any UI or selecting a shared service.

## Proposed information architecture

- **Voice profiles:** named, reusable capability compositions with independent STT/TTS/wake selections, language, voice, playback/capture options and explicit compatible settings. Agent identity, voice identity and activation phrase are separate choices.
- **Wake words:** select/import supported models or templates, enable/disable, adjust provider-defined sensitivity, test detections and display status. Optional enrollment wizard or training job only when supported; distinguish custom phrase, speaker verifier, and speech-to-text phrase matching. No wake event grants authority or proves speaker identity.
- **Vocal identity:** select predefined voices, preview, create a consented reference-conditioned identity or enrolment where supported, and manage/deactivate/delete it. Fine-tuning and reference conditioning are different operations. Show effective model/voice and supported language/controls; do not claim current Piper or other providers support cloning without evidence.
- **Speech and audio:** microphone/output selection via qualified native providers, mute, input test and bounded playback, language, endpointing and optional DSP parameters (VAD, echo control). Show effective state and fallback explicitly; never auto-enable recording when opening the editor.
- **Execution:** optionally expose available providers, local/remote policy, strict vs preference-based CPU/GPU choice, resource limits and actual supported capability information; do not claim unqualified devices. Model acquisition links to Passarela optionally; advanced training/diagnostics can be separate tools.
- **Privacy and permissions:** review capture/voice identity enrollment, destination, consumer authorization and data retention. Visual preferences, camera permission and other modalities are deferred extensions; not prerequisites for the voice panel.

Use simple task-oriented defaults and provider-specific advanced settings only when supported. Show unsupported operations with rationale, not fake controls. Localize labels and instructions, including pt-BR; follow native Zune input, navigation, accessibility and keyboard conventions, with visible state/errors. Do not require audio cues as the only feedback.

## Native preference semantics — candidate, not persistence decision

Study Test / Use / Save / Cancel with a clear distinction between editing a draft, bounded preview and active/persisted selections:

- Test validates and runs an explicitly authorized bounded preview, while keeping the editor open. Prefer isolated sessions/preview scope; if an active setting is temporarily changed, retain and safely restore previous working state. Do not change other applications' capture policy indirectly.
- Use applies a validated profile for the chosen scope without necessarily persisting it beyond the current session; Save explicitly persists the selected configuration. Cancel discards unsaved edits and reverts preview effects where possible; it cannot undo separately authorized exports/training jobs or external irreversible actions. Surface those operations independently.
- Evaluate normal AROS ENV:/ENVARC: conventions for small non-sensitive preferences/profile references (application-specific namespace rather than appropriating SYS paths); assess atomic update, recovery and concurrent editors. Do not freeze directory names, serialization, system/global defaults, durable provider, or use ENV:/ENVARC: for raw recordings, embeddings, private training datasets, credentials or provider-internal checkpoints. No new assign is necessary. Choose appropriate explicitly agreed private storage separately; avoid implying OS-level isolation that AROS cannot enforce.
- Profile IDs, version/revision, capability/adapter identity, artifact identity and explicit overrides should be stable enough for validation; do not serialize live handles, pointers or raw device ordinals as durable identities. Keep local/remote and strict/fallback selection explicit. Distinguish default suggestion from an application/session override: a candidate precedence is explicit authorized session > application > user default > provider safe default, bounded by authorization and resource policy, not user preferences overriding safety. Scope and persistence still require evidence/owner approval.
- Applying across clients is not a blanket live reload. Validate available providers, model and resources; negotiate safe activation, drain/quiesce prior sessions, reject stale events and report failure or partial availability. Preserve prior valid profiles where possible; a consumer may opt out of updates and keep its explicit profile. Avoid mandatory global service or global mutable model state.

## Concrete user journeys

### Wake phrase

1. Select profile and language; discover which methods the actual provider supports. Choose imported/pretrained detector, local template enrollment or separately supported neural training/preparation.
2. For enrollment, explain purpose and local/remote data path, obtain explicit recording permission, guide sample capture with input-level/quality feedback and cancellation. Number of examples/duration are provider-dependent; no fixed guarantee.
3. Create a draft detector or reference to a training job. For training, show dataset/validation requirements, progress, completion/failure/cancel and resulting artifact where supported; a draft is not active. Do not pretend enrollment itself trained a model.
4. Run a positive phrase and negative/confusable/noise preview; distinguish short interactive check from measured false accepts/hour and held-out qualification. Expose sensitivity in meaningful provider-native units with warnings about trade-offs. Explicitly apply/save the tested profile and provide reset/rollback/deletion.

### Personal voice

1. Choose compatible synthesis engine, language and existing voice or personal identity method. Check enrollment/cloning availability, consent and allowed use. Record one's own voice or another speaker only with verified-as-practical explicit permission; scope genuinely authorized. No secret recording or silent upload.
2. Guide bounded capture or explicit import and quality feedback; allow re-record/discard. Reference conditioning/embedding creation may be quick or expensive; offline fine-tuning may be a separate job and need different resources. Report method, local/remote destination and retention before use, with local default.
3. Preview a short user-supplied or standard text, explicitly play back synthetic audio and show effective voice/model. No background synthesis or automatic publication. Save identity only with consent and deliberate action; share/export only separately with rights, synthetic disclosure and explicit destination.
4. Manage reference/embedding/adapter access, revoke or delete, stop future use, and distinguish local deletion from already exported copies or active jobs. Application consent may differ from speaker consent; where enforceable, authorize each consumer separately. Do not claim perfect security or impersonation prevention on an operating system lacking the relevant enforcement facilities; treat missing guarantees as limitations and do not expose risky sharing defaults.

See [Inference model-training strategy](https://github.com/JJDSNT/aros-inference/blob/main/docs/model-training.md), [W7](https://github.com/JJDSNT/aros-inference/blob/main/docs/wake-word-roadmap.md), [TB5/VO2/VO3](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-roadmap.md) and [Voice architecture](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-architecture.md). Preserve these existing gates and provider responsibility; no new training library or guaranteed cloning capability.

## Deferred validation / development approach

These checkpoints are research sequencing, not additional Express gates:

1. **Native UX and contract audit:** inspect Zune PrefsEditor and shipped preferences, KITTY preferences, Voice profile descriptors/lifetimes, Passarela Zune integration and relevant SDK. Compare one shared editor, per-component panels and standalone tools; avoid unnecessary central dependencies. Produce low-fidelity task flow and profile contract gap list, not a frozen UI.
2. **Minimal proof of concept when approved:** start with actual qualified provider selection, profile save/use/test semantics and test playback/wake controls where supported. Prove reusable headless operations and an independent non-agent client; no mock feature presented as functional.
3. **Enrollment/personalization:** add W7/TB5 workflows only as corresponding native providers are qualified. Keep job preparation, storage and UI lifetimes separate; extend to optional training tooling rather than duplicating engines.
4. **Shared consumption and trust:** prove two native consumers can select the same compatible profile with isolated state and explicit overrides; test missing models/providers, malformed settings, denied permissions, reset/restart, cancel, rollback and stale notifications, resource/queue bounds, privacy (no implicit recording/persistence/egress), deletion and accessibility/localization. Measure startup/preview latency and resource impact; test with and without Passarela or Agents. Preserve current resident/async constraints and report unsupported configurations.
5. **Packaging and extension:** decide editor naming/location, optional dependencies, persistence and additional panels only after evidence and owner review. Preserve existing Voice Express acceptance; Visual/training/GPU capabilities do not become dependencies for KITTY or the initial panel.

No source-code implementation, mock UI delivery, external provider integration or platform security guarantee is implied. This proposal is recorded at suite level because multiple independent repositories would consume its eventual profile contracts.
