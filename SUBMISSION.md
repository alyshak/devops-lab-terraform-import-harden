# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the plan that hardened the bucket (public access block, versioning, encryption, lifecycle rule, TLS-only policy). Why did it say `update in-place` and not `replace`? What would `replace` have done to the files?

**Your answer:**

data.external.me: Reading...
data.external.me: Read complete after 2s [id=-]
data.aws_caller_identity.current: Reading...
data.aws_caller_identity.current: Read complete after 0s [id=686699774218]
aws_s3_bucket.exports: Refreshing state... [id=clippy-exports-alisha-686699774218]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_s3_bucket_lifecycle_configuration.exports will be created
  + resource "aws_s3_bucket_lifecycle_configuration" "exports" {
      + bucket                                 = "clippy-exports-alisha-686699774218"
      + expected_bucket_owner                  = (known after apply)
      + id                                     = (known after apply)
      + region                                 = "us-east-1"
      + transition_default_minimum_object_size = "all_storage_classes_128K"

      + rule {
          + id     = "expire-exports"
          + status = "Enabled"
            # (1 unchanged attribute hidden)

          + expiration {
              + days                         = 30
              + expired_object_delete_marker = false
            }

          + filter {
              + prefix = "exports/"
            }

          + noncurrent_version_expiration {
              + noncurrent_days = 30
            }
        }
    }

  # aws_s3_bucket_policy.https_only will be created
  + resource "aws_s3_bucket_policy" "https_only" {
      + bucket = "clippy-exports-alisha-686699774218"
      + id     = (known after apply)
      + policy = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "s3:*"
                      + Condition = {
                          + Bool = {
                              + "aws:SecureTransport" = "false"
                            }
                        }
                      + Effect    = "Deny"
                      + Principal = "*"
                      + Resource  = [
                          + "arn:aws:s3:::clippy-exports-alisha-686699774218",
                          + "arn:aws:s3:::clippy-exports-alisha-686699774218/*",
                        ]
                      + Sid       = "DenyInsecureTransport"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + region = "us-east-1"
    }

  # aws_s3_bucket_public_access_block.exports will be created
  + resource "aws_s3_bucket_public_access_block" "exports" {
      + block_public_acls       = true
      + block_public_policy     = true
      + bucket                  = "clippy-exports-alisha-686699774218"
      + id                      = (known after apply)
      + ignore_public_acls      = true
      + region                  = "us-east-1"
      + restrict_public_buckets = true
    }

  # aws_s3_bucket_server_side_encryption_configuration.exports will be created
  + resource "aws_s3_bucket_server_side_encryption_configuration" "exports" {
      + bucket = "clippy-exports-alisha-686699774218"
      + id     = (known after apply)
      + region = "us-east-1"

      + rule {
          + blocked_encryption_types = (known after apply)
          + bucket_key_enabled       = (known after apply)

          + apply_server_side_encryption_by_default {
              + kms_master_key_id = (known after apply)
              + sse_algorithm     = "AES256"
            }
        }
    }

  # aws_s3_bucket_versioning.exports will be created
  + resource "aws_s3_bucket_versioning" "exports" {
      + bucket = "clippy-exports-alisha-686699774218"
      + id     = (known after apply)
      + region = "us-east-1"

      + versioning_configuration {
          + mfa_delete = (known after apply)
          + status     = "Enabled"
        }
    }

Plan: 5 to add, 0 to change, 0 to destroy.

Update in place means Terraform added tags to the same bucket.
Replace means delete the old bucket and create a new one.

### Q2. Paste the `terraform plan` that detected drift after `./drift.sh` changed the bucket, and the apply that fixed it. Who changed what, and how would you find out in a real company?

**Your answer:**

data.external.me: Reading...
data.external.me: Read complete after 1s [id=-]
data.aws_caller_identity.current: Reading...
data.aws_caller_identity.current: Read complete after 0s [id=686699774218]
aws_s3_bucket.exports: Refreshing state... [id=clippy-exports-alisha-686699774218]
aws_s3_bucket_versioning.exports: Refreshing state... [id=clippy-exports-alisha-686699774218]
aws_s3_bucket_public_access_block.exports: Refreshing state... [id=clippy-exports-alisha-686699774218]
aws_s3_bucket_server_side_encryption_configuration.exports: Refreshing state... [id=clippy-exports-alisha-686699774218]
aws_s3_bucket_policy.https_only: Refreshing state... [id=clippy-exports-alisha-686699774218]
aws_s3_bucket_lifecycle_configuration.exports: Refreshing state... [id=clippy-exports-alisha-686699774218]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create
  ~ update in-place

Terraform will perform the following actions:

  # aws_s3_bucket_lifecycle_configuration.exports will be created
  + resource "aws_s3_bucket_lifecycle_configuration" "exports" {
      + bucket                                 = "clippy-exports-alisha-686699774218"
      + expected_bucket_owner                  = (known after apply)
      + id                                     = (known after apply)
      + region                                 = "us-east-1"
      + transition_default_minimum_object_size = "all_storage_classes_128K"

      + rule {
          + id     = "expire-exports"
          + status = "Enabled"
            # (1 unchanged attribute hidden)

          + expiration {
              + days                         = 30
              + expired_object_delete_marker = false
            }

          + filter {
              + prefix = "exports/"
            }

          + noncurrent_version_expiration {
              + noncurrent_days = 30
            }
        }
    }

  # aws_s3_bucket_versioning.exports will be updated in-place
  ~ resource "aws_s3_bucket_versioning" "exports" {
        id                    = "clippy-exports-alisha-686699774218"
        # (3 unchanged attributes hidden)

      ~ versioning_configuration {
          ~ status     = "Suspended" -> "Enabled"
            # (1 unchanged attribute hidden)
        }
    }

Plan: 1 to add, 1 to change, 0 to destroy.

I ran terraform apply, which turned versioning back on and restored the rule.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle (from your IAM user name): alisha
== Your code ==
PASS  terraform fmt -check is clean
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The bucket in AWS ==
PASS  the bucket clippy-exports-alisha-686699774218 still exists
PASS  customer file exports/2026-01.csv is untouched
PASS  customer file exports/2026-02.csv is untouched
PASS  customer file exports/2026-03.csv is untouched
PASS  all four public access block options are on
PASS  versioning is Enabled
PASS  default encryption is on (AES256 or aws:kms)
PASS  lifecycle: objects under exports/ expire after 30 days
PASS  lifecycle: noncurrent versions expire after 30 days
PASS  bucket policy denies requests that are not HTTPS (aws:SecureTransport = false)
PASS  the bucket is tagged Project=clippy and lab=terraform-import-harden
== Terraform state ==
PASS  the state tracks the bucket and its settings (6 or more resources)
PASS  terraform plan finds nothing to change (the code is the truth, no drift)
PASS  terraform output bucket_name prints the name

ALL CHECKS PASSED (17/17)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, your handle alisha
PASS  no S3 bucket named clippy-exports-alisha-*
PASS  no terraform state file left in terraform/

