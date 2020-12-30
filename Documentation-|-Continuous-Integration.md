## Initial Concerns
I needed to set up CI to build, run and test my app, which revealed multiple issues to solve.
- I need something to build and run the Angular app (a runner)
  - I need the runner to be free
- How do I run unit tests?
- For a runner with only a CLI, how do I perform e2e tests with the GUI?

## Setup
For this project, I used GitHub Actions, which is a system to build and run workflows.
- **This would be the runner**
- GitHub Actions is free for public GitHub repositories

I then followed [this tutorial](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-nodejs) to get an idea how to use Actions for my uses.

From here, I broke down the steps needed to build, run and test Angular apps into:
- Install Chrome
- Install dependencies
- Unit tests
- End-to-End tests