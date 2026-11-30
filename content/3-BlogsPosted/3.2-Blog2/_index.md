---
title: "AWS S3: Lifecycle configured to delete data, why can storage fees still be charged?" [1]
date: 2026-11-04 [2]
weight: 2 [2]
chapter: false [2]
pre: " <b> 3.2. </b> " [2]
---


Suppose an **Amazon S3 bucket** has **Versioning** enabled, holds 100 objects (with only one version per object), and has a Lifecycle Rule configured to automatically expire current versions after 7 days [3].

The developer expects old data to be deleted and storage costs to decrease [4].

However, after Lifecycle processes all 100 objects, the **Object Count may increase from 100 to 200** [5].

Old objects are no longer accessible via their standard keys, yet the data still exists and may continue to incur charges [6].

**Why is that?** [7]

![S3 Lifecycle and Versioning Illustration](/images/3-baiviet/bai2.jpg) [7]

## 1. The Reason Lies in S3 Versioning [8]

In a Versioning-enabled bucket, when Lifecycle Expiration processes a current version, S3 does not permanently delete the data; instead, it creates a **Delete Marker** as the new current version [8].

The previous data version becomes a **Noncurrent Version** [9].

With the initial 100 objects: [10]
- 100 Current Versions become 100 Noncurrent Versions [10].
- S3 creates an additional 100 Delete Markers [11].
- Total Object Count increases from 100 to 200 [11].

The Delete Marker prevents the object from being returned when accessed via standard keys [12].

However, **Noncurrent Versions are still stored** and can continue to incur costs [13].

**Note:** A doubling of the Object Count does not mean storage costs double as well [14].

## 2. A Point to Note: Lifecycle Timeline [15]

`Expiration` and `NoncurrentVersionExpiration` do not start counting time from the same point in time [15].

Suppose the configuration is: [16]
- `Expiration = 7 days` [16]
- `NoncurrentDays = 30` [16]

Illustrative timeline: [17]
- **Day 0:** Upload object [17].
- **Around Day 7:** Object becomes eligible for Expiration. When Lifecycle processes it, S3 creates a Delete Marker and the old version becomes noncurrent [17].
- **Around Day 37:** If the version became noncurrent on Day 7, it only becomes eligible for permanent deletion after 30 days, assuming no other retention conditions apply [18].

Thus, **30 days are counted from when the version becomes noncurrent**, not from the upload date [19].

The above milestones are illustrative, as AWS applies rounding rules for Lifecycle timing and executes processing asynchronously [20].

## 3. If Data Has Not Decreased, What Should You Check? [21]

Instead of only looking at **Total Object Count**, you should also check: [21]

- **Delete Markers increase:** Check Object Versions and metrics such as `DeleteMarkerObjectCount` and `NonCurrentVersionStorageBytes` in S3 Storage Lens to identify whether old data is still retained [22].
- **Noncurrent Storage does not decrease:** Check `NoncurrentVersionExpiration`, `NoncurrentDays`, and Lifecycle Rule filters. If `NewerNoncurrentVersions` is configured, both the time and version count conditions must be met [23].
- **Incomplete Multipart Uploads:** Check `IncompleteMultipartUploadStorageBytes` and consider configuring `AbortIncompleteMultipartUpload` to clean up incomplete uploads [24].
- **Costs do not decrease accordingly:** Review Storage Class, minimum storage duration charges, and details in AWS Billing [25].

Additionally, when Noncurrent Versions have been deleted but Delete Markers remain, you can check the **Expired Object Delete Markers** cleanup mechanism [26].

Another important point: Lifecycle processes asynchronously, but AWS applies storage charge changes when an object becomes eligible for expiration, even if the actual deletion operation occurs later. Noncurrent Versions not yet eligible for deletion may continue to incur charges [27].

## 4. Connection to Real-World Applications [28]

Suppose a restaurant recommendation website uses Amazon S3 to store user photos [28].

When a user clicks **"Delete Photo"**, the application might delete metadata or create a Delete Marker, but older photo versions still remain on S3 [29].

Therefore, when designing data deletion features, you must weigh the trade-offs between: [30]

- Data recovery capabilities [31].
- Storage costs [31].
- Permanent deletion requirements [31].

## Key Takeaways [32]

**Lifecycle Expiration is not synonymous with Permanent Deletion in a Versioning-enabled bucket.** [32]

Don't just check whether an object has disappeared. Check both the stored versions and configure Lifecycle rules appropriately [33].

### Original Post [34]

[Read post on Facebook](https://www.facebook.com/share/p/18Z3mD7KML/) [34]

### References (AWS Official Documentation) [35]

1. [Troubleshooting Amazon S3 Lifecycle issues](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-lifecycle.html) [36]
2. [Lifecycle configuration elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html) [36]
3. [Amazon S3 Storage Lens metrics glossary](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_metrics_glossary.html) [36]
4. [Managing the lifecycle of objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) [36]
