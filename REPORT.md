# Assignment #6: Report

**Name:** Albert Bastakoti
**Student ID:** 801291837
**Email:** abastako@charlotte.edu

---

## Seed and day

Seed used for `datagen.py`: `801291837`

Your day for query 3: `2026-09-28`

Account used: Own AWS account, US East (Ohio) (`us-east-2`)

---

## The Glue job

The two lines printed by the job on Glue (Run details, Cloudwatch logs, Output logs):

```
trips written: 60000   zone_daily rows: 750
total revenue: 1102623.91
```

![Glue run](screenshots/1_glue_run.png)
![S3 partitions](screenshots/2_s3_partitions.png)

Duration: 1 minute 18 seconds. The job used 2 G.1X workers (2 DPUs). At the
us-east-1 price of $0.44 per DPU-hour, the estimate is
`2 * 78/3600 * $0.44 = $0.0191`, or about `$0.02`.



I did not have to start or manage a Docker Spark cluster. Glue provisioned the Spark
workers, ran the job, and shut them down afterward. In exchange, I had less control over
the cluster environment and its configuration.



## Catalog and Athena

![Tables](screenshots/3_tables.png)
![Query 3](screenshots/4_athena_q3.png)

Size of `raw/`: 3.4 MB. Size of `processed/`: 1.8 MB.



The result of each query is in `results/`. One sentence on what each result tells you, and
its Data scanned:

- Query 1: The five highest-revenue pickup zones for the month; Airport ranked first.
  Data scanned: 6.25 KB.
- Query 2: Trips, revenue, and average fare grouped by payment type; card had the most
  trips and revenue, while cash had the highest average fare. Data scanned: 286.24 KB.
- Query 3: The busiest pickup hour in each borough on 2026-09-28 (Central: 23, East: 0,
  North: 8, South: 5, West: 4). Data scanned: 2.29 KB.

The sum over all trips scanned 268.99 KB; the sum for 2026-09-28 scanned 9.19 KB.
The Glue job wrote the trips as Parquet partitioned by `pickup_date`. Athena used
partition pruning to read only the matching date partition for the day-only query, rather
than scanning all date partitions.



Athena bills by data scanned. The original CSV is row-oriented and does not allow Athena
to read just the `fare` column, so the query must scan more of each row. Parquet is by
columns and compressed, reducing the bytes read. Partitioning by date also lets Athena
skip unrelated date folders for the day-only query.



## Security

The role used `AmazonS3FullAccess`. Write the IAM policy (JSON) that would give the job only
what it needs: read `raw/`, write `processed/`, in your bucket only.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GetBucketLocation",
      "Effect": "Allow",
      "Action": "s3:GetBucketLocation",
      "Resource": "arn:aws:s3:::ridecity-801291837"
    },
    {
      "Sid": "ListRideCityInputAndOutputPrefixes",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::ridecity-801291837",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "raw",
            "raw/*",
            "processed",
            "processed/*"
          ]
        }
      }
    },
    {
      "Sid": "ReadRawInput",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ridecity-801291837/raw/*"
    },
    {
      "Sid": "WriteProcessedOutput",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::ridecity-801291837/processed/*"
    }
  ]
}
```

## Cleanup

![Cleanup](screenshots/5_cleanup.png)

Deleted in order: Glue job `ridecity-a6`, crawler `ridecity-crawler`, the `ridecity_db`
database and its tables, bucket `ridecity-801291837`, Glue assets bucket
`aws-glue-assets-098250135539-us-east-2`, and IAM role `ridecity-glue-role`.



## Problems

The Glue job and crawler initially failed because their S3 paths still contained the
`<your student ID>` placeholder. I replaced it with `801291837` in the bucket paths.
Athena initially returned `SCHEMA_NOT_FOUND` because I accdentally named the data base `ridecity_db ` with a trailing
space. I updated the SQL's FROM statement to include the database name with quotes including the space `FROM "ridecity_db ".[table name]`.


