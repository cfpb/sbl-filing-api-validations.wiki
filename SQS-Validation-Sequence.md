```mermaid
---
title: SQS Validation Flow
---
sequenceDiagram
    filing-api->>s3: write csv
    s3->>cfpb-regtech-dev-s3-queue-test: sqs message
    sqs-csv-poller->>cfpb-regtech-dev-s3-queue-test: pull message
    sqs-csv-poller->>sqs-csv-poller: convert csv to parquets
    sqs-csv-poller->>s3: write pqs and .done_pqs
    s3->>cfpb-regtech-dev-pqs-validate: sqs message
    sqs-pqs-poller->>cfpb-regtech-dev-pqs-validate: pull message
    sqs-pqs-poller->>validator-job: create k8s job
    validator-job->>s3: scan parquets and validate
    validator-job->>s3: write result pqs and .done_res
    s3->>cfpb-regtech-dev-res-aggregate: sqs message
    sqs-res-poller->>cfpb-regtech-dev-res-aggregate: pull message
    sqs-res-poller->>s3: scan _res parquets
    sqs-res-poller->>sqs-res-poller: translate to report and json formats
    sqs-res-poller->>s3: write report csv
    sqs-res-poller->>database: store validation results in submission
