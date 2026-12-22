# Job Scheduler – LLD

## Problem Statement

Design and implement a Job Scheduler that allows users to schedule tasks for execution at specific times or recurring intervals.

The scheduler should support multiple users, different task types, recurring schedules, and execution status tracking.

## Requirements

1. A user should be able to create, view, pause, and cancel a job.
2. A job should have a task definition containing the task type and required payload.
3. Support recurring schedules such as daily, weekly, and custom intervals.
4. A job should execute whenever its scheduled time is reached.
5. The system should track execution status and relevant execution details.
6. Failed executions should support retries.
7. Multiple scheduler instances and workers should be supported without creating duplicate executions.
8. The design should allow new task types and scheduling frequencies to be added easily.

## Example

A user schedules a report-generation task to run every 30 minutes.

The scheduler should trigger the task at the scheduled intervals and maintain its execution history and status.

## Expectations

- Design the core classes, interfaces, enums, and their relationships.
- Define clear responsibilities for scheduling, job management, and task execution.
- Handle concurrency, retries, and failure scenarios.
- Implement the design in Java.
