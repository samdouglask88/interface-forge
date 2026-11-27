# Contributing to Interface Forge

Use a GitHub issue to propose substantial workflow changes, or open a focused pull request for a small correction. Include the skill name, a representative prompt, the behavior you observed, and the result you expect. Use synthetic examples and follow the [code of conduct](CODE_OF_CONDUCT.md). Report sensitive issues through the [security policy](SECURITY.md).

## Prepare and verify a change

1. Keep `SKILL.md` focused on scope, routing, and workflow. Put specialized material in the guide it belongs to and link that guide from the entry point.
2. Preserve the skill name and frontmatter conventions. Verify relative links and test the affected workflow with a representative prompt. Record the agent, version, invocation method, and what you observed.
3. For Design Pro, use the [evaluation cases](evaluations/design-pro.md) or add a synthetic case that exercises the change. Distinguish textual results from rendered or interaction checks.
4. Update both public READMEs when installation or compatibility changes. Add user-visible changes to the [changelog](CHANGELOG.md).
5. In the pull request, explain the decision and list the checks you ran. Keep personal paths, private project references, credentials, and real client data out of the patch and examples.

Submit material you own or have permission to contribute under [Apache-2.0](LICENSE). For any third-party material, disclose its source, license, redistribution permission, and required notices in the pull request so maintainers can assess inclusion. Preserve existing notices.
