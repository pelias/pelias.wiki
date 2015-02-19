In order to measure relative quality improvements we need to set up a way of running automated tests inside a continuous delivery pipeline.

### Grouping Tests

We need to set up a way of linking individual tests to one or more issue/milestones so that we can measure velocity for that bug/feature over time.

### Testing Locally

Developers need to be able to run tests locally to measure an improvement in search quality before creating a Pull Request. It should be possible for developers to run tests for a specific geographic region and/or specific functionality to reduce the need for setting up large indeces or staging environments just for testing.

### Brittle Tests

Test scripts should be able to handle some fluctuation in results. Tests which break on every release should be re-factored to allow some leniency.

### Reporting

Users need to be able to create reports to visualise the quality of each metric.

This is useful for **API Users** before deciding to adopt a specific service or to **Developers** before contributing their time.

Product owners should be able to quickly establish if a release had a positive or negative impact.

### Ease of Use

Testing tools should be as accessible as possible so that bugs are promptly reported and addressed. The tools should be simply enough for non-technical users to engage with regularly if need-be.