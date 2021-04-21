This contains only one file, `node.js.yml` - the file that defines the workflow for GitHub Actions.

In the file, we:
- Tell the runner to use Node.js version (10/x, 12.x, 14.x)
- Install Chrome
- Install dependencies
- Run (headless) unit tests
- Run (headless) E2E tests