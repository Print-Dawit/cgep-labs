# compliant-s3

This module enforces SC-28, AU-3, AU-6, CM-6, and AC-3 (NIST 800-53 Rev 5) on a single AWS S3 bucket, built with Terraform as part of the GRC Engineering Club's CGE-P lab series (Lab 2.3). 
Each control maps to a specific resource and is cited in the code where it is enforced: 
- AES-256 server-side encryption (SC-28),
- a four-flag public access block (AC-3),
- access logging to a separate encrypted, non-public log bucket for later review (AU-3, AU-6),
- and versioning plus provider-level `default_tags` that apply four required compliance tags to every resource, so none can be left off (CM-6).

Instead of screenshots, the evidence is machine-readable: `terraform show -json` output for the plan and the resulting state is committed under `evidence/lab-2-3/`, and I confirmed the same settings independently by querying the S3 API directly (encryption, versioning, public access block, logging) in `eu-north-1`. The resources were destroyed after the evidence was captured, so the committed JSON is the record of what was deployed. This is a first primitive, not a complete control set.
