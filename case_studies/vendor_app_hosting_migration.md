# Moving a vendor-built app into company-owned infrastructure

*Built for Kalapata, a holding company in Mexico. The app is built and maintained by an external vendor;
this page covers only the infrastructure I designed and ran. The repositories are private.*

## The situation

The group's internal reporting app (its first module serves the legal team; more modules for every company
are on the way) was split across hosting the company did not control: the API and the front end on the
vendor's own accounts, the database on a single virtual machine. The data and the code belong to the
company, so the goal was simple to state: everything in accounts the company owns and pays for, nothing
that depends on one person's machine or login, and a cost that matches what the app actually does.

## Sizing from a measurement, not a guess

Before choosing anything I measured the load.

- **31 days of VM metrics:** daily average CPU under 0.1%, one 5-minute spike to about one busy core.
- **A training day,** sampled from inside the database: two sessions of two hours, about two active users.
  The database was busy for about 1.8 seconds per session, indistinguishable from idle.
- **Projection:** scaling two users to the 60 expected gives about one second of database time per minute,
  under 2% of one vCPU. A linear scale from two users is weak evidence, but the margin was about two
  orders of magnitude, so the smallest tier of every option fit. The plan says to re-measure on the first
  real production day.

The comparison covered managed platform, managed database on the cloud provider and plain VMs, on cost, latency between API and database, backups and who can reach what. The deciding factor was not
the database tier but the network: putting the API and the database in the same region and the same
private network removed a cross-region round trip on every query.

## The architecture

```mermaid
flowchart TB
    user["Users<br/>(browser)"]
    subgraph render["Render (company workspace)"]
        web["Static site<br/>front end"]
        api["Web service<br/>API"]
        db[("Postgres<br/>no external access")]
        sync["Cron job<br/>nightly backup"]
    end
    subgraph aws["AWS (company account)"]
        docs[("S3: documents<br/>private, versioned")]
        backups[("S3: backups<br/>write-only, versioned, 90-day expiry")]
    end
    user -- HTTPS --> web
    user -- HTTPS --> api
    api -- private network --> db
    api -- "uploads; signed URLs" --> docs
    user -. "downloads via signed URL" .-> docs
    sync -- pg_dump --> db
    sync -- PutObject only --> backups
```

- **Infrastructure as code.** The whole stack is a Render Blueprint in the app repo: services, database,
  cron job, environment variable names. `render blueprints validate` returning zero actions is the drift
  check after any manual change.
- **The database has no public endpoint.** Its allow list is empty; it was opened to a single address only
  for the cutover and closed again, then the Blueprint was validated to confirm it.
- **Files live in S3, not on the app's disk.** The database keeps only records and metadata. Downloads go
  from the browser straight to S3 through short-lived signed URLs, so they never pass through the API or
  count against the platform's bandwidth.
- **Backups the backup job cannot destroy.** The nightly job dumps the database to a versioned bucket with
  an IAM user that can only `PutObject`: it cannot read, list or delete, and versioning keeps an
  overwritten dump. Old dumps expire after 90 days. The platform's own point-in-time recovery covers the
  short window; the bucket covers the long one.
- **Secrets were regenerated, not copied.** Session and token secrets were created new for the new stack.

## The cutover

The move was rehearsed twice before it happened: once on the old machine and once on the target, with a
non-superuser role over TLS, which is how the real restore would run. An inventory script (row count per
table and every sequence value) ran on both sides; the cutover was done only when the diff came back empty.

The rehearsal on the target found the real risk. The database's migration ledger did not match the
repository: one migration had been applied from a feature branch under a different number, and three
others were applied without being recorded. The ORM would have retried an already-applied migration, so
**every deploy after the cutover would have failed**. The discriminator was to build the schema from the
repository's migrations on an empty database and compare: it was identical to production's, so replacing
the ledger was enough, and the fix became a scripted step of the cutover.

While the cutover was on hold, the same job ran every night as a copy from the old database into the new
one, comparing inventories at the end and warning when production carried a migration the repository did
not. That made "bring the vendor's changes into the main repo" a step of the runbook instead of a
surprise on the night.

On the night: the old API suspended, dump and restore in under a minute, ledger fixed, migrations run as a
job with nothing to apply, inventory identical (26 tables, 15 sequences, about 29,000 rows). The rollback
path was written down before starting: reactivate the old API, which still pointed at the untouched
database.

## Working with the vendor afterwards

- The vendor keeps write access to the code through pull requests and has no access to the hosting
  accounts: anything needed there (variables, logs, jobs) goes through the company.
- `staging` is the default branch and does not deploy; production moves only by a fast-forward of
  `staging` that I push, tagged with the release date. Rulesets require a PR on `staging` and block force
  pushes and deletions.

## Result

- In production on the new stack since 2026-11-11.
- About **85% lower** monthly infrastructure cost, before the variable cost of stored documents.
- Every account, bucket and secret belongs to the company; the database is reachable only from the API.

## What is left

- Re-measure the load once the app has real daily users, as the sizing assumed.
