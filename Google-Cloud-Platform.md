## Overview

**[Google Cloud Platform][GCP] (GCP)** is a major cloud provider.

## CLI tools

The **[Google Cloud CLI]** is a set of command-line (CLI) tools for interacting with the Google cloud. They also provide a helpful [cheatsheet] as well as [tutorials] for getting started.

## SDKs

* [Go](https://cloud.google.com/go/docs/reference)
* [Node.js](https://cloud.google.com/nodejs/docs/reference)
* [Python](https://cloud.google.com/python/docs/reference)
* [Others…](https://cloud.google.com/apis/docs/cloud-client-libraries)

## Terraform/OpenTofu

* [Official documentation](https://cloud.google.com/docs/terraform)
* [hashicorp/google](https://library.tf/providers/hashicorp/google/latest)

GCP has native Terraform integration. You can enable it in the CLI with:

```bash
gcloud components install config-connector --quiet
gcloud components install terraform-tools --quiet
```

[GCP]: https://cloud.google.com/docs/
[Google Cloud CLI]: https://cloud.google.com/sdk/docs
[cheatsheet]: https://cloud.google.com/sdk/docs/cheatsheet
[tutorials]: https://cloud.google.com/docs/get-started/
