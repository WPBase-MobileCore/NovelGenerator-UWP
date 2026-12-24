# Agent guide for NovelGenerator-UWP

Read this file, README.md and CONTRIBUTING.md before changing code.

## Project structure

- `NovelGenerator.csproj` / `Package.appxmanifest`: UWP application and package metadata.
- `AI/`: API client, prompts and staged generators; `AI/RAG/`: worldbook retrieval.
- `Pipeline/`: state machine, orchestration and stage events.
- `Core/`, `Models/`: persistence, settings and serialized data models.
- `Pages/`, `Services/`, `Common/`, `Themes/`: UI, export and support code.
- `build_and_package.ps1`: local signed three-platform bundle workflow.

## Build and test

Open `NovelGenerator.sln` in Visual Studio with UWP tools and SDK 22621. Use the
documented Debug build for interactive development. `build_and_package.ps1` restores,
builds and signs a Release x86/x64/ARM bundle using the existing development certificate.
CI builds unsigned packages and must not require the certificate. No standalone test
project exists in this repository; record manual checks as manual checks.

Required validation: compile affected declared architectures, exercise the changed
generation stage with synthetic data and verify EPUB/TXT export when affected. Do not
claim automated coverage that does not exist.

## Technical constraints

- Package minimum is 10240 for ARM/x86/x64. ARM64 has an existing csproj-specific minimum
  of 16299; preserve both declarations and never raise the global manifest minimum.
- Declared architectures: ARM, ARM64, x86, x64. UAP 22621 and UWP platform package 6.2.14.
- Preserve package identity `NovelGenerator`, namespace `novelgen`, stored JSON schema and
  API profile compatibility. Do not store API keys in plaintext.
- Original project code/docs are MIT; preserve third-party terms.

## Do not

- Do not commit PFX/certificates, API keys, generated novels, packages or local settings.
- Do not weaken validation or remove retries to hide failures.
- Do not force-push, reset shared branches, run store releases or migrate user data without
  an explicit maintainer decision and rollback plan.

## Rollback boundary

Keep data-model changes backward compatible. Revert focused commits after checking for
concurrent work; never delete or rewrite a user's local novel library as a rollback step.
