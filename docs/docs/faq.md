# FAQ & Contact

## Does the profiler write to the model itself?

No. It computes the statistics and returns them as `momaUpdates` /
`momaCreates`. The platform's Airflow, which holds DMM write access, applies
them. This keeps write access in one place.

## Which datasets can it profile?

Any onboarded streaming relational dataset whose structure and
`dg:DatabaseConnection` are registered in the model. It handles both a single
table with a station column (e.g. the NOA weather stream) and one table per
station (e.g. the EMY/HNMS stations). The dataset id alone drives the run.

## What window does it use?

A sliding window (7 days by default), anchored on the stream's own observation
timestamps, refreshed on a daily schedule by Airflow.

## How are missing values handled?

Missing-value rates are first-class statistics: every column record carries
`missingCount` and `missingPercentage`. A fully empty or all-missing column
still produces a valid record (e.g. numeric `mean: null`) rather than failing.

## How do I read the errors?

All errors use the common DataGEMS error format with a `correlationId` — see
[Error Codes](error-codes.md). Report the `correlationId` when asking for help.

## Contact

For any questions, you can consult this FAQ, check if there is a relevant
[issue](https://github.com/datagems-eosc/streaming_interval_profiler/issues)
answering your question, or contact the
[DataGEMS Help Desk](https://datagems.eu/contact-us/).
