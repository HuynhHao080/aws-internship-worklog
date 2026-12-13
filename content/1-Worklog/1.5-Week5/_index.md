---
title: "Week 5 Worklog"
menuTitle: "Week 5 Worklog"
date: 2026-08-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

## Weekly objectives {#week-5-objectives}

- Understand how S3 organizes buckets, objects and object keys.
- Review how to protect S3 data and manage object versions.
- Read how to configure the AWS CLI and perform basic S3 operations.

## Work during the week {#tasks-for-the-week}

| Day | Activity | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Amazon S3 concepts** <br> - Distinguish a bucket from the objects it stores. Use the example `images/logo.png` to identify the object key and its `images/` prefix. <br> - Review bucket naming and Region selection when creating a bucket in the console. | [27/07/2026](#monday-27072026) | 27/07/2026 | [Introduction to Amazon S3](https://000057.awsfcaj.com/1-introduce/) <br> [Create an S3 bucket](https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/) |
| Tue | **Access controls and encryption** <br> - Read the bucket policy example that requires clients to request SSE-S3. Compare the lab results for uploads with and without the encryption setting. <br> - Review how S3 Block Public Access rejects a request to grant a public ACL on an object. | [28/07/2026](#tuesday-28072026) | 28/07/2026 | [Require SSE-S3 encryption](https://000069.awsfcaj.com/4-requiresse/) <br> [S3 Block Public Access](https://000069.awsfcaj.com/6-s3pba/) |
| Wed | **Versioning and data lifecycle** <br> - Follow the example that uploads `index.html` again under the same key and uses **Show versions** to see both versions. Review what a delete marker does. <br> - Review lifecycle rules for changing storage classes or expiring older versions. Identify when S3 Intelligent-Tiering may be useful. | [29/07/2026](#wednesday-29072026) | 29/07/2026 | [Bucket Versioning](https://000057.awsfcaj.com/8-versioning/) <br> [Storage classes and version management](https://000057.awsfcaj.com/12-notes/) |
| Thu | **Installing and configuring the AWS CLI** <br> - Review AWS CLI v2 installation on Windows and Ubuntu and use `aws --version` to check the installed version. <br> - Read how to set up a default profile and a named profile. Identify where credentials, the Region and JSON output format are configured. <br> - Review `aws configure list` and `aws configure get region --profile devops` to inspect the active configuration. | [30/07/2026](#thursday-30072026) | 30/07/2026 | [Install and configure the AWS CLI](https://000011.awsfcaj.com/3-installcli/) |
| Fri | **S3 operations from the AWS CLI** <br> - Review the example that lists buckets with the selected profile using `aws s3 ls --profile devops`. <br> - Follow the lab's use of `aws s3 cp` to upload a sample file and `aws s3 ls s3://bucket-name` to check the resulting object. | [31/07/2026](#friday-31072026) | 31/07/2026 | [Check resources by profile](https://000011.awsfcaj.com/4-infras/) <br> [AWS CLI with Amazon S3](https://000011.awsfcaj.com/5-s3/) |

## Weekly results {#week-5-achievements}

- Identified an S3 object by bucket, key and VersionId.
- Recorded the profile, Region and bucket checks that make CLI output easier to interpret.

[PDF upload and version design in week 16]({{< relref "/1-Worklog/1.16-Week16" >}})

### Daily notes

#### Monday (27/07/2026)

- Read bucket, object, and key structure through a file prefix example.
- Recognize that prefixes organize and filter objects and that the Region is selected at bucket creation.

#### Tuesday (28/07/2026)

- Distinguish encryption at rest from blocking public access.
- Use the bucket policy example to see how uploads are evaluated against an encryption condition.

#### Wednesday (29/07/2026)

- See how one key can retain multiple versions and how a delete marker affects default retrieval.
- Identify when a lifecycle rule can transition storage classes or manage old versions.

#### Thursday (30/07/2026)

- Review how to check the CLI version and inspect a named profile.
- Check the Region, profile, and configuration source before working with a bucket.

#### Friday (31/07/2026)

- Follow a CLI example that lists buckets, uploads a sample, and verifies the object.
- Compare the target bucket and key with the listing to verify the destination.

### Practice notes

#### Identify the exact S3 object

Keep the bucket, object key and version together. This makes it possible to identify a specific upload even if the next upload uses the same key. The same idea appears in the [PDF pipeline design in Week 16]({{< relref "/1-Worklog/1.16-Week16" >}}).

#### Example of two uploads under one key

Suppose I upload index.html twice under the same key in a versioned bucket. To inspect the first copy, I select its version and record its bucket, key and version ID. A later upload leaves that reference intact. I review access rules to see who can read it, encryption settings to see how it is stored and lifecycle rules to understand how older versions are managed.

{{< worklog-navigation >}}
