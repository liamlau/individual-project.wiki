Angular has built-in testing tools using Karma for unit testing. With these tools, it was simple to
set up test fixtures and scenarios for the unit tests in the application. Core functionality tested
includes:
- Building of components
- Correctness testing of all three algorithms (Section 6.3)
- Ensuring core functions of algorithm services work as expected

These tests, in conjunction with the project’s CI workflow system, continually ensured core
functionality worked as expected and allowed for more confident programming - features could
be added without fear of disrupting a different part of the application. This testing also had the
added benefit of accelerating development - little time was required to be spent manually running
tests.