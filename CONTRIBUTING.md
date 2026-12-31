# Contributing to Xellai

Thanks for your interest in helping. Xellai is at the planning stage, so ideas and design feedback are as useful as code right now.

## Ways to help

- Suggest a feature, or describe a problem you've had running a store.
- Comment on open issues and proposals.
- Improve the documentation.
- Pick up an issue. Those labelled [`good first issue`](https://github.com/xellai-engine/xellai/labels/good%20first%20issue) are the best place to start.

## Before you write code

- **Small fixes**, such as typos and broken links: open a pull request directly.
- **Anything larger**: open an issue first so we can agree on the approach before you spend time on it.
- **Taking an existing issue**: leave a comment so nobody duplicates your work.

## Making a pull request

1. Fork the repository and create a branch from `main`.
2. Make your change. Keep each pull request to one topic.
3. Add tests for any change in behavior, and update the documentation if needed.
4. For Rust changes, run:

   ```sh
   cargo fmt --all
   cargo clippy --all-targets -- -D warnings
   cargo test
   ```

   These apply once the first Rust code lands.
5. Open the pull request. The description box is already filled with our format, so complete each section.

A maintainer will review it and may ask for changes. That's a normal part of the process.

### Pull request titles

Use `type: short description`, such as `fix: stop carts from accepting negative quantities`.

- `feat`: a new feature
- `fix`: a bug fix
- `docs`: documentation only
- `refactor`: a code change that doesn't change behavior
- `test`: adding or fixing tests
- `chore`: maintenance, such as settings and dependencies

## Working on commerce code

- Store money as whole numbers in the currency's smallest unit, never as floating point.
- Make payment and order operations safe to retry.
- Never commit API keys, passwords or real customer data, including in tests.

## Questions

Not sure about something? [Open an issue](https://github.com/xellai-engine/xellai/issues/new/choose) and ask. Beginner questions are welcome.

By taking part, you agree to follow our [code of conduct](CODE_OF_CONDUCT.md). Your contributions are licensed under the project's [MIT License](LICENSE).
