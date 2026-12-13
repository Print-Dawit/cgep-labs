# compliant-gcs-bucket

A Terraform module that creates a Google Cloud Storage bucket with compliance controls built in, so consumers cannot opt out of them. It enforces:

- **SC-12** (cryptographic key establishment): a customer-owned Cloud KMS key ring and key.
- **SC-13** (cryptographic protection): the bucket is encrypted with that key (CMEK), rotated every 90 days.
- **SC-28** (protection of information at rest): default CMEK encryption on the bucket.
- **AC-3** (access enforcement): uniform bucket-level access and public access prevention enforced.
- **CM-6** (configuration settings): required labels (`project`, `environment`, `managed_by`, `compliance_scope`) are always merged on top of consumer labels.
- **AU-11** (audit record retention): object versioning plus a retention policy, with validation requiring at least 365 days when `environment == "prod"`.

The module also returns a `compliance_attestation` output: a machine-readable map of the controls it enforced.
