---
slug: /development/ai-guidelines
sidebar_position: 3
title: "AI-Assisted Contributions"
---

# Halcyon AI-Assisted Contribution Guidelines

You may use AI tools to contribute to Halcyon, but you are the author of record and fully responsible for what you submit. "The AI wrote it" is never an explanation.

## Scope

These rules cover chat assistants, code completion beyond single-line suggestions, and coding agents. They apply to code, build scripts, resources, translations, and documentation. They bind everyone equally, including maintainers and the project lead. They add to the normal review process and do not replace it.

## Requirement Keywords

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) and [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174), only when they appear in all capitals.

## Rules

### 1. Understand every line

- You **MUST** be able to explain what each change does, why it is needed, and what it could break.
- You **MUST** answer review questions yourself. Relaying an AI's reply to the reviewer does not count.
- You **MUST NOT** submit code you cannot explain.
- You **SHOULD** address review feedback until the change is merged or withdrawn.

### 2. Test it yourself

- A human **MUST** build the change and run it on a real device or a suitable target. A successful compile is not a test.
- You **MUST** state the device, Android version, build type, and the steps you ran.
- You **SHOULD** exercise nearby behavior where relevant: reboot, rotation, dark theme, large screens, logcat, and SELinux denials.
- You **MUST** say what you could not test. You **MUST NOT** present an AI's claim of testing as your own result.

### 3. No proprietary or unknown-origin code

- You **MUST NOT** submit code derived from proprietary software, including decompiled or leaked OEM apps, frameworks, and SDKs.
- You **MUST NOT** feed such material to an AI tool and submit the output. Rewording or translating it does not clean it.
- If output appears copied from an existing project, you **MUST** either credit it under its license or discard it.

### 4. Respect licenses and authorship

- You **MUST** follow the license of the file and repository you modify. Much of AOSP is Apache 2.0; the Linux kernel is GPL-2.0-only.
- New source files **SHOULD** carry the appropriate SPDX license identifier.
- You **MUST NOT** move GPL code into Apache-licensed components.
- You **MUST NOT** remove or rewrite copyright headers, license notices, or author attribution.
- Ported commits **MUST** keep their original author.

### 5. Keep it clean

- You **SHOULD** reuse existing AOSP and Halcyon APIs, utilities, and resources.
- Code **MUST NOT** contain needless duplication, dead code, unused imports or resources, or leftover debug logs.
- Comments **MUST** explain only non-obvious logic or side effects, not narrate the code.
- You **MUST NOT** use dirty hacks to hide a problem: swallowed exceptions, arbitrary delays, disabled checks, or broad SELinux allow rules.
- An unavoidable workaround, including a device-specific check, **MUST** be justified in the commit message.
- Each commit **MUST** contain one logical change, without unrelated reformatting or refactors.
- Commit messages **SHOULD** be concise, with longer explanation only for what is not obvious.

### 6. Keep secrets out of AI tools

- You **MUST NOT** give an AI tool signing keys, tokens, credentials, server access details, or user data.
- Agents **MUST NOT** have unattended permission to push, merge, or change infrastructure.

## Disclosure and Commit Format

You **MUST** disclose substantial AI help with an `Assisted-by` trailer; single-line completion and spelling fixes are exempt. AI tools **MUST NOT** add `Signed-off-by`: only the human submitter signs off. This follows the approach in the Linux kernel's AI coding assistant rules.

```text
Settings: Fix crash when opening clock preferences

The fragment read the preference before it was inflated.
Move the lookup after addPreferencesFromResource().

Test: m Settings; flashed on <device>, opened and rotated the screen
Assisted-by: <tool>:<model>
Signed-off-by: Your Name <you@example.com>
```

## Before You Submit

- [ ] I read the whole diff and can explain it.
- [ ] I built and tested it myself, and listed how in the commit message.
- [ ] Nothing comes from proprietary or unknown-origin code.
- [ ] Licenses, headers, and authorship are intact.
- [ ] No duplicates, dead code, hacks, or unrelated changes.
- [ ] AI help is disclosed and the sign-off is mine.

## Enforcement

Reviewers **MAY** reject a change that breaks these rules without reviewing the rest of it. They **MAY** ask you to explain any part before merging. Repeated violations, hidden AI use, or false test claims **MAY** lead to loss of contribution or maintainer access. A license or provenance violation **MUST** be reverted as soon as it is confirmed.

## Acknowledgements

These guidelines are inspired by the LineageOS AI Coding Assistants policy and the Linux kernel's guidance on AI coding assistants. Halcyon is not affiliated with or endorsed by either project on this policy.
