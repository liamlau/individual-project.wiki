End-to-end testing in Angular is done using Protractor - a test framework that runs tests against
an application as if they were running in a real browser, interacting with it exactly as a user
would. This simulation allows a developer to script exact actions they would like to test, matching
it against an expected application state to test features. This approach makes the implementation
of end-to-end tests straightforward and relatively effortless.

The end-to-end tests implemented include:
- Home content correctly displays
- Links to other content pages (About, Algorithms, Feedback) work properly
- Elements on all content pages display correctly
- Algorithm page displays correctly
- Algorithm page playback controls work as expected
- Algorithm page functionality works as expected

These end-to-end tests were run on every version pushed to GitHub through continuous inte-
gration, ensuring constant robustness throughout development.