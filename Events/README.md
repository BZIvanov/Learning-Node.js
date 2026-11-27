# Events

## In practice

An import job can emit a progress event after each batch of records. A logging listener can record the count, and a separate listener can relay it to an admin dashboard. The importer only needs to publish the progress data, so either listener can be changed independently.

## Official docs

Read the [Node.js Events documentation](https://nodejs.org/download/release/latest-v26.x/docs/api/events.html) for more details.
