# Contributing to AWS Toolkit for VS Code

Thanks for taking the time to help improve the AWS Toolkit! We greatly value
feedback and contributions from the community.

Reviewing this document will maximize your success in working with the
codebase and sending pull requests.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Code Contribution Workflow](#code-contribution-workflow)
- [Code Style and Standards](#code-style-and-standards)
- [Testing Requirements](#testing-requirements)
- [How to Report Bugs and Request Features](#how-to-report-bugs-and-request-features)
- [Communication Channels and Community](#communication-channels-and-community)
- [Review Process](#review-process)
- [Additional Resources](#additional-resources)

## Getting Started

This project is set up as a typescript monorepo. The documentation throughout this project
is referring to the subprojects [`packages/toolkit/`](./packages/toolkit/) and [`packages/core/`](./packages/core/).
See [arch_develop.md](./docs/arch_develop.md#monorepo-structure) to understand the
structure of this package before contributing.

### Find Things to Do

If you're looking for ideas about where to contribute, consider
[_good first issue_](https://github.com/aws/aws-toolkit-vscode/labels/good%20first%20issue)
issues or browse [help wanted](https://github.com/aws/aws-toolkit-vscode/labels/help%20wanted) labels.

### Quick Links

- **Architecture**: [arch_overview.md](./docs/arch_overview.md)
- **Testing Philosophy**: [TESTPLAN.md](./docs/TESTPLAN.md)
- **Code Guidelines**: [CODE_GUIDELINES.md](./docs/CODE_GUIDELINES.md)
- **Web Mode**: [web.md](./docs/web.md)

## Development Setup

### Prerequisites

To develop this project, install these dependencies:

-   [Visual Studio Code](https://code.visualstudio.com/Download)
-   [NodeJS and NPM](https://nodejs.org/) (latest version of both)
-   [Typescript](https://www.typescriptlang.org/)
-   [Git](https://git-scm.com/downloads)
    -   (optional) Set `git blame` to ignore noise-commits: `git config blame.ignoreRevsFile .git-blame-ignore-revs`
-   [AWS `git secrets`](https://github.com/awslabs/git-secrets)
-   [TypeScript + Webpack Problem Matcher](https://marketplace.visualstudio.com/items?itemName=amodio.tsl-problem-matcher)
    -   Not installing will result in the following error during building: `Error: Invalid problemMatcher reference: $ts-webpack-watch`
-   (optional) [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)
-   (optional) [Docker](https://docs.docker.com/get-docker/)

### Clone and Install

Then clone the repository and install NPM packages:

```bash
git clone git@github.com:aws/aws-toolkit-vscode.git
cd aws-toolkit-vscode
npm install
```

### Open the Project

Due to the monorepo structure of the project, you must have the `aws-toolkit-vscode/packages/toolkit` folder open as root folder in the workspace.

**Recommended approach:** 
```
File > Open Workspace from File > choose aws-toolkit-vscode/aws-toolkit-vscode.code-workspace
```

### Run the Extension

To run the extension from VSCode as a Node.js app:

1. Select the Run panel from the sidebar.
2. From the dropdown at the top of the Run pane, choose `Extension`.
3. Press `F5` to launch a new instance of VSCode with the extension installed and the debugger attached.

To run the extension from VSCode in "web mode" (a browser app, or "PWA"):

1. Select the Run panel from the sidebar.
2. From the dropdown at the top of the Run pane, choose `Extension (web)`.
3. Press `F5` to launch a new instance of VSCode (web mode) with the extension installed and the debugger attached.

### Build the Extension

When you launch the extension or run tests from VSCode, it will automatically build the extension and watch for changes.

You can also use these NPM tasks (see `npm run` for the full list):

-   To build once:
    ```bash
    npm run compile
    ```
-   To build and watch for file changes:
    ```bash
    npm run watch
    ```
-   To build a release artifact (VSIX):
    ```bash
    npm run package
    ```
    -   This uses webpack which may exhaust the default Node heap size on Linux.
        To fix this set `--max-old-space-size`:
        ```bash
        export NODE_OPTIONS=--max-old-space-size=8192
        ```
-   To build a "debug" VSIX artifact (faster and does not minify):
    ```bash
    npm run package -- --debug
    ```

## Code Contribution Workflow

### Before You Start

Before sending a pull request:

1. **Check for existing work**: Search existing open and recently merged pull requests to avoid duplicate work.
2. **Discuss significant changes**: Open an issue to discuss any substantial work before starting.
3. **Treat all work as PUBLIC**: Private `feature/x` branches will _not_ be squash-merged at release time.
   - Avoids mistakes (accidental exposure to public)!
   - Avoids needing to erase (squash-merge) history.
4. **Work against latest**: Check that you are working against the latest source on the `master` branch.

### Step-by-Step Contribution Process

1. **Fork the Repository**
   ```bash
   # Click the 'Fork' button on GitHub
   # Then clone your fork
   git clone git@github.com:YOUR-USERNAME/aws-toolkit-vscode.git
   cd aws-toolkit-vscode
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/my-feature-name
   # or
   git checkout -b fix/bug-description
   ```

3. **Make Your Changes**
   - Follow the [project guidelines](#code-style-and-standards)
   - Focus on the specific change you are contributing
   - Don't reformat all the code - it makes reviews difficult

4. **Write Tests**
   - All code changes require tests
   - See [Testing Requirements](#testing-requirements)

5. **Commit Your Changes**
   - Use [clear commit messages](#commit-messages)
   - Reference related issues

6. **Update the Changelog**
   
   Pull requests that change **customer-impacting behavior** must include a changelog item(s). Run one or both of the following commands:

   For changes relevant to Amazon Q:
   ```bash
   npm run newChange -w packages/amazonq
   ```
   
   For changes relevant to AWS Toolkit:
   ```bash
   npm run newChange -w packages/toolkit
   ```

   **Changelog Best Practices:**
   - Describe the change from the _user's perspective_
   - ✅ Good: `Connection wizard sometimes shows the old (stale) connection`
   - ✅ Good: `Faster startup after VSCode restarts`
   - ❌ Bad: `Remove the cache when the connection wizard is re-launched` (implementation details)
   - ❌ Bad: `Update telemetry definitions` (not customer-impacting)
   - For bug fixes, describe the _problem being fixed_, not "Fixed..."
   - To update an existing changelog item, edit its `.changes/next-release/….json` file

7. **Run Tests Locally**
   ```bash
   npm run test
   npm run lint
   ```

8. **Push to Your Fork**
   ```bash
   git push origin feature/my-feature-name
   ```

9. **Create a Pull Request**
   - [Create a pull request](https://help.github.com/articles/creating-a-pull-request/) to the `master` branch
   - Fill out the pull request template
   - Link related issues

10. **Respond to Feedback**
    - Pay attention to CI failures
    - Address reviewer comments
    - Stay involved in the conversation

### Branching Strategy

- **main/master**: Primary development branch
- **feature/**: For new features
- **fix/**: For bug fixes
- **docs/**: For documentation changes

### Commit Messages

Your commit messages should follow this structure:

- **Format**: `type(scope): subject...`
- **Types**: `build`, `ci`, `config`, `deps`, `docs`, `feat`, `fix`, `perf`, `refactor`, `style`, `telemetry`, `test`, `types`
  - "chore" is intentionally rejected because it tends to be over-used
  - User-facing changes should use "feat" or "fix" and include a changelog item
- **Scope**: lowercase, <30 chars
- **Subject**: must be <100 chars

**Example**: `fix(s3): handle large file uploads correctly`

Source control (Git) is our source-of-truth, not GitHub. However since most PRs are squash-merged, it's most important that your [pull request description](#pull-request-description) is well-formed.

If you expect your commits to be preserved ("regular merge"), follow [these guidelines](https://cbea.ms/git-commit/):
- Subject: single line up to 50-72 characters
- Imperative voice ("Fix bug", not "Fixed"/"Fixes"/"Fixing")
- Body: describe the change as a Problem/Solution pair

## Code Style and Standards

### Architecture and Guidelines

-   Architecture: [arch_overview.md](./docs/arch_overview.md)
-   Project patterns and practices: [CODE_GUIDELINES.md](./docs/CODE_GUIDELINES.md)
-   [VS Code Extension Guidelines](https://code.visualstudio.com/api/references/extension-guidelines)
    -   [Webview guidance](https://code.visualstudio.com/api/ux-guidelines/webviews)
-   [VS Code API Documentation](https://code.visualstudio.com/api/references/vscode-api)
-   [VS Code Extension Capabilities](https://code.visualstudio.com/api/extension-capabilities/common-capabilities)

### TypeScript Best Practices

- **Use TypeScript features**: Leverage types, interfaces, and generics
- **Avoid `any`**: Use specific types whenever possible
- **Use `const` and `let`**: Avoid `var`
- **Async/Await**: Prefer async/await over raw Promises
- **Error handling**: Always handle errors appropriately

### Code Quality Standards

- **Naming Conventions**:
  - Classes: `PascalCase`
  - Functions/Variables: `camelCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Private members: prefix with `_` when needed
- **Line Length**: Maximum 120 characters (configured in Prettier)
- **Formatting**: Use Prettier (configured in package.json)
- **Linting**: Use ESLint (configured in .eslintrc.js)

### Important Technical Notes

-   VSCode extensions have a [100MB](https://github.com/Microsoft/vscode-vsce/issues/179) file size limit.
-   `src/testFixtures/` is excluded in `.vscode/settings.json`, to prevent VSCode from treating its files as project files.
-   The codebase provides [globals](https://github.com/aws/aws-toolkit-vscode/blob/c6ad8ecd602fab64b563519dc2a455ee0b252dde/src/shared/extensionGlobals.ts#L55),
    which must be used instead of some common javascript globals. In particular, clock-related things like `Date` and `setTimeout`
    must not be used directly, instead use `globals.clock.Date` and `globals.clock.setTimeout`. [#2343](https://github.com/aws/aws-toolkit-vscode/pull/2343)
-   VSCode extension examples: <https://github.com/microsoft/vscode-extension-samples>

### Custom Lint Rules

The package.json 'devDependencies' includes `eslint-plugin-aws-toolkits`. This is a local eslint plugin where we define custom lint rules.

To add additional lint rules:

1. Define a new rule in `plugins/eslint-plugin-aws-toolkits/lib/rules`
2. Create a test in `plugins/eslint-plugin-aws-toolkits/test/rules` and run with `npm run test`
3. Register your rule in `plugins/eslint-plugin-aws-toolkits/index.ts`
4. Enable your rule in `.eslintrc`

Use an AST viewer such as https://astexplorer.net/ when writing lint rules.

## Testing Requirements

See [TESTPLAN.md](./docs/TESTPLAN.md) to understand the project's test structure, mechanics and philosophy.

### Running Tests

You can run tests directly from VSCode or the command line.

**From VSCode:**

1. Select `View > Debug`, or select the Debug pane from the sidebar
2. From the dropdown, select the `Extension Tests` configuration
3. Press `F5` to run tests with the debugger attached

**From Command Line:**

```bash
npm run test
npm run testInteg
```

Tests will write logs to `./.test-reports/testLog.log`.

### Run a Specific Test

To run a single test:

-   Run the _Extension Tests (current file)_ launch-config
-   Use Mocha's [it.only()](https://mochajs.org/#exclusive-tests) or `describe.only()`
-   Run in your terminal:

    Unix/macOS/POSIX shell:
    ```bash
    TEST_FILE=../core/src/test/foo.test.ts npm run test
    ```
    
    Powershell:
    ```powershell
    $Env:TEST_FILE = "../core/src/test/foo.test.ts"; npm run test
    ```

### Testing Best Practices

-   Use `function ()` and `async function ()` syntax for `describe()` and `it()` callbacks [instead of arrow functions.](https://mochajs.org/#arrow-functions)
-   Do NOT include any `await` functions in `describe()` blocks directly (usage in `before`, `beforeEach`, `after`, `afterEach`, and `it` blocks is fine)
    -   `await` in `describe()` causes the framework to always evaluate the `describe` block and can cause issues
    -   Tests that require a premade value from a Promise should initialize the value as a `let` and make the `await`ed assignment in `before()`

### Coverage Report

You can find the coverage report at `./coverage/amazonq/lcov-report/index.html` and `./coverage/toolkit/lcov-report/index.html` after running the tests.

### Copy-Paste Detection

If the "Copy-Paste Detection" CI job fails, check locally:

```bash
npx jscpd --config .github/workflows/jscpd.json --pattern packages/…/src/foo.ts
```

See the [jscpd cli documentation](https://github.com/kucherenko/jscpd/tree/master/apps/jscpd) for more options.

## How to Report Bugs and Request Features

### Reporting Bugs

We welcome bug reports! Please use the GitHub issue tracker and include:

- **Clear Title**: Briefly describe the problem
- **Detailed Description**: What happened vs. what you expected
- **Steps to Reproduce**: Detailed steps to recreate the issue
- **Environment Information**:
  - VSCode version
  - Extension version
  - Operating system
  - AWS region (if applicable)
- **Logs**: Enable debug logs and include relevant output
  - See [Enabling Debug Logs](#enabling-debug-logs)
- **Screenshots**: If applicable, add screenshots

**Before filing:**
- Check [existing open issues](https://github.com/aws/aws-toolkit-vscode/issues)
- Check [recently closed issues](https://github.com/aws/aws-toolkit-vscode/issues?q=is%3Aissue+is%3Aclosed)

### Requesting Features

For feature requests, please include:

- **Problem Statement**: What problem does this solve?
- **Proposed Solution**: How should it work?
- **Alternatives**: Other solutions you've considered
- **Use Case**: Real-world scenario where this would help
- **Additional Context**: Any other relevant information

### Enabling Debug Logs

How to enable more detailed debug logs in the extensions:

1. Open the Command Palette (`cmd/ctrl` + `shift` + `p`), then search for "View Logs". Choose either `AWS: View Logs` or `Amazon Q: View Logs`.
2. Click the gear icon on the bottom right and select `Debug`
3. Click the gear icon again and select `Set As Default`
4. Open the Command Palette again and select `Reload Window`
5. Now you should see additional `[debug]` prefixed logs in the output

**Note**: Debug logs may contain sensitive information. Review logs before sharing publicly.

## Communication Channels and Community

### Getting Help

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and general discussions
- **Pull Request Comments**: For feedback on specific changes

### Community Guidelines

We are committed to providing a welcoming and inspiring community for all.

**Our Standards:**

- **Be Respectful**: Treat everyone with respect and kindness
- **Be Patient**: Remember that maintainers and contributors often volunteer their time
- **Be Collaborative**: Work together to find the best solutions
- **Be Constructive**: Provide helpful, actionable feedback
- **Be Inclusive**: Welcome newcomers and encourage diverse perspectives

**Unacceptable Behavior:**

- Harassment, discrimination, or offensive comments
- Trolling or insulting/derogatory comments
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate in a professional setting

### Response Times

- We aim to respond to issues and PRs within a few business days
- Complex changes may require more time for review
- If you haven't received a response after a week, feel free to politely ping the thread

## Review Process

### What Happens After You Submit a PR

1. **Automated Checks**: CI runs tests, linting, and other checks
2. **Initial Triage**: A maintainer reviews the PR for overall approach
3. **Detailed Review**: Code review for correctness, style, and best practices
4. **Feedback Loop**: You may need to make changes based on feedback
5. **Approval**: Once approved, a maintainer will merge your PR

### Review Criteria

Reviewers consider:

- **Functionality**: Does it work as intended?
- **Tests**: Are there adequate, meaningful tests?
- **Code Quality**: Is it clean, maintainable, and well-documented?
- **Performance**: Are there performance implications?
- **Security**: Are there security concerns?
- **User Experience**: For UI changes, is the UX good?
- **Compatibility**: Does it work in all supported environments?
- **Breaking Changes**: Are breaking changes necessary and well-documented?

### Tips for Faster Reviews

- **Keep PRs Focused**: Smaller PRs are easier to review
- **Write Good Descriptions**: Explain the what and why
- **Add Visual Aids**: Screenshots/GIFs for UI changes
- **Respond Promptly**: Address feedback quickly
- **Test Thoroughly**: Ensure all tests pass
- **Follow Guidelines**: Adhere to code style and contribution guidelines

### After Your PR is Merged

- Your changes will be included in the next release
- You'll be credited in the release notes
- Thank you for contributing!

## Additional Resources

### Prerelease Artifacts

-   CI automatically publishes GitHub [prereleases](https://github.com/aws/aws-toolkit-vscode/releases)
    for `master` and `feature/x` branches, including `.vsix` artifacts which can
    be used to test the latest build for that branch
-   PR artifacts: each pull request is processed by an AWS CodeBuild job which
    runs all tests and provides the build result via the _Details_ link

### Debugging Integration Tests

Check for recent changes in:
-   https://github.com/microsoft/vscode-python (releases)
-   https://github.com/aws/aws-sam-cli/releases
-   https://github.com/aws/aws-sam-cli-app-templates/ (`master` branch, not releases!)

### Web Mode

The AWS Toolkit VSCode extension has support (with limited functionality) for running in a web browser, eg [vscode.dev](https://vscode.dev).

See [web.md](./docs/web.md) for working with the web mode implementation of the extension.

### Tooling and Developer Settings

#### Toolkit Developer Settings (`aws.dev.*`)

The [DevSettings](https://github.com/aws/aws-toolkit-vscode/blob/479b9d45b5f5ad30fc10567e649b59801053aeba/src/shared/settings.ts#L553) class defines various developer-only settings. To use a setting, add it to your `settings.json`. At runtime, if the Toolkit reads any of these settings, the "AWS" statusbar item will change its color.

The `aws.dev.forceDevMode` setting enables or disables Toolkit "dev mode".

#### Logging

-   Use `getLogger()` to log debugging messages, warnings, etc.
    ```typescript
    getLogger().error('topic: widget failed: %O', { foo: 'bar', baz: 42 })
    ```
-   Log messages are written to the extension Output channel (`AWS Toolkit Logs` or `Amazon Q Logs`)
-   Use the `aws.dev.logfile` setting to set a fixed logfile path:
    ```json
    "aws.dev.logfile": "~/awstoolkit.log"
    ```
    Then tail the logfile:
    ```bash
    tail -F ~/awstoolkit.log
    ```

#### Service Endpoints

Override endpoints per-service using `aws.dev.endpoints`:

```json
"aws.dev.endpoints": {
    "s3": "http://example.com"
}
```

Refer to the SDK [API models](https://github.com/aws/aws-sdk-js/tree/master/apis) for service IDs.

### CodeCatalyst Blueprints

See [docs/vscode-config.md](./docs/vscode-config.md) for creating VSCode IDE settings for CodeCatalyst blueprints.

### Environment Variables

See the [full list of environment variables](./CONTRIBUTING.md#environment-variables) in the complete documentation.

### SAM/CFN JSON Schema

See [docs/cfn-schema-support.md](./docs/cfn-schema-support.md) for how to improve the JSON schema for SAM and CloudFormation `template.yaml` files.

### AWS SDK Generator

See [generateServiceClient.ts documentation](#aws-sdk-generator) for generating TypeScript definitions from API models.

### Font and Icon Generation

For contributing icons:

1. Place the icon in `resources/icons/[category]` (e.g., `resources/icons/aws/cloudwatch/log-stream.svg`)
2. Run `npm run generateIcons` to update `package.json`
3. Commit the changes
4. Use the icon: `getIcon('aws-cloudwatch-log-stream')`

See [docs/icons.md](docs/icons.md) for importing icons from other projects.

### VSCode Marketplace

The [marketplace page](https://marketplace.visualstudio.com/itemdetails?itemName=AmazonWebServices.aws-toolkit-vscode) is defined in `packages/toolkit/README.md`.

**Important Notes:**

1. Don't delete images from `docs/marketplace/` unless the _current published_ release doesn't depend on them
2. `HEAD` implies that URLs depend on the current default branch (`master`)

### Using New VSCode APIs

The minimum required vscode version is decided by supported vscode-compatible targets. You can still use latest APIs by checking the version:

```typescript
if (semver.gte(vscode.version, '1.64.0')) {
    // Use 1.64+ API
} else {
    // Fallback for older versions
}
```

Full example: https://github.com/aws/aws-toolkit-vscode/blob/7cb97a2ef0a765862d21842693967070b0dcdd49/src/shared/credentials/defaultCredentialSelectionDataProvider.ts#L54-L76

### Preview Releases and Experiments

-   **Experimental features**: Settings in `aws.experiments` are available for customers to discover and enable
-   **Developer-only features**: Use `aws.dev.forceDevMode` for features not presented to customers
-   **Beta artifacts**: See `src/dev/beta.ts` for private beta launch logic

## Code of Conduct

This project has adopted the [Amazon Open Source Code of Conduct](https://aws.github.io/code-of-conduct).
For more information see the [Code of Conduct FAQ](https://aws.github.io/code-of-conduct-faq) or contact
opensource-codeofconduct@amazon.com with any additional questions or comments.

## Security Issues

If you discover a potential security issue in this project we ask that you
notify AWS/Amazon Security via the [vulnerability reporting
page](http://aws.amazon.com/security/vulnerability-reporting/). Please do
**not** create a public issue.

## Licensing

See the [LICENSE](https://github.com/aws/aws-vscode-toolkit/blob/master/LICENSE) file for our project's licensing. We will ask you to confirm the licensing of your contribution.

We may ask you to sign a [Contributor License Agreement (CLA)](http://en.wikipedia.org/wiki/Contributor_License_Agreement) for larger changes.

---

Thank you for contributing to the AWS Toolkit for VS Code! 🎉
