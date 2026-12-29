# CarePlus Support Analytics: Automated End-to-End Data Pipeline Using AWS, Redshift and Power BI

An end-to-end pipeline that cleans support tickets and system logs stored in Amazon S3, loads them into Amazon Redshift Serverless and reports on them in Power BI.

## Architecture

```mermaid
flowchart LR
    A[S3: raw logs, .log] --> B[Lambda + pandas]
    B --> C[S3: processed logs, Parquet]
    C --> D[Lambda: COPY]
    D --> R[(Redshift Serverless)]
    E[S3: raw tickets, CSV] --> F[Lambda trigger] --> G[Glue job]
    G --> H[S3: processed tickets, Parquet]
    H --> I[Lambda: COPY] --> R
    R --> P[Power BI]
```

## Tools

AWS S3, Lambda, Glue, Redshift Serverless, IAM, CloudWatch, Python (pandas, psycopg2), SQL, Power BI

## S3 layout

```
<your-bucket>/
├── support-logs/raw/
├── support-logs/processed/
├── support-tickets/raw/
└── support-tickets/processed/
```

## How it works

**Logs**
1. A Lambda function cleans each raw log file with pandas and writes Parquet.
2. An S3 event on `support-logs/processed/` starts `incremental_data_load_logs`.
3. That function runs `COPY` to append the file to `public.support_logs`.

**Tickets**
1. The Lambda function `automate_support_ticket_etl` starts the Glue job `ETL_support_ticket1`.
2. The job converts data types, filters out negative interaction counts, renames `issuecat` to `issue_category` and corrects priority spellings.
3. A new Parquet file in `support-tickets/processed/` triggers a Lambda function that runs `COPY` into `public.support_tickets`.

## Redshift tables

```sql
CREATE TABLE public.support_logs (
    log_timestamp TIMESTAMP,
    log_level     VARCHAR(20),
    component     VARCHAR(100),
    ticket_id     VARCHAR(50),
    session_id    VARCHAR(50),
    ip            VARCHAR(45),
    response_time BIGINT,
    cpu           DOUBLE PRECISION,
    event_type    VARCHAR(50),
    error         BOOLEAN,
    user_agent    VARCHAR(300),
    message       VARCHAR(300),
    debug         VARCHAR(150)
);

CREATE TABLE public.support_tickets (
    ticket_id        VARCHAR(50),
    created_at       TIMESTAMP,
    resolved_at      TIMESTAMP,
    agent            VARCHAR(100),
    priority         VARCHAR(20),
    num_interactions BIGINT,
    issue_category   VARCHAR(100),
    channel          VARCHAR(50),
    status           VARCHAR(30)
);
```

Load command:

```sql
COPY public.support_tickets
FROM 's3://<your-bucket>/support-tickets/processed/'
IAM_ROLE '<your-redshift-role-arn>'
FORMAT AS PARQUET
REGION '<your-region>';
```

## Setup

1. Create the S3 folders, Redshift workgroup, database and tables.
2. Create the Lambda functions and Glue job, giving each IAM role only the access it needs.
3. Add the `psycopg2` layer to each loader function.
4. Add the S3 triggers.
5. Connect Power BI to the Redshift endpoint (port 5439).

Keep passwords in AWS Secrets Manager. Never commit credentials.

## Power BI dashboard

Total logs, logged tickets, average CPU, average response time, logs by user agent and log level, and response time ranges, filtered by date.

Ticket Insights: total, resolved, open and escalated tickets, agents, average interactions and resolution time, broken down by channel, status, agent, issue category and priority.

## Challenges solved

- Fixed `COPY` errors caused by column count and Parquet schema mismatches.
- Renamed the reserved column `timestamp` to `log_timestamp` and updated Power Query.
- Added a Lambda layer for `psycopg2`.
