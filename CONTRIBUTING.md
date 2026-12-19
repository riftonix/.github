# Contributing to RiftOniX

We welcome bug reports, documentation fixes, tests, and code contributions to
RiftOniX projects. This guide applies across the organization. If a repository
has its own contributing guide, follow that guide.

## Before you start

- Search the project's issues and pull requests for related work.
- For a new feature or a change to existing behavior that needs design input,
  open an issue first so maintainers can discuss the scope with you. Small fixes
  can go straight to a pull request.
- Check the project README and `docs/` for setup, build, and test commands.
- If the project uses OpenSpec, we recommend using it for substantial changes
  to documented behavior. OpenSpec is optional for small changes.

## Report a bug or suggest a feature

Use the affected repository's issue tracker and choose a template if one is
available. For a bug, include the project version or commit, relevant tool
versions, the smallest example that reproduces it, and what you expected versus
what happened. Remove credentials and private data from manifests and logs.

For a feature request, describe the problem, your use case, and what you do today
to work around it, if applicable.

Report security issues privately. See the [RiftOniX Security Policy](https://github.com/riftonix/.github/blob/master/SECURITY.md).

## Open a pull request

1. Fork the repository and create a branch from its default branch.
2. Keep the PR focused on one logical change and follow the project's existing
   style. Update affected tests and documentation where relevant.
3. Run the checks documented by the project. If you could not run a check,
   say why in the PR.
4. Open the PR against the upstream default branch unless the project directs
   you elsewhere. Explain what changed, why, and how to verify it. Link the
   related issue or explain why there isn't one.
5. Check CI and respond to review feedback. GitHub may require a maintainer to
   approve the initial workflow run for a PR from a fork.

## License

Unless the project states otherwise, contributions are made under the license
of the repository receiving the contribution. See its `LICENSE` file.
