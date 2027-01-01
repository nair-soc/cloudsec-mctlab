# Cloud Security Detection Lab

A small AWS CloudTrail detection and response lab, with a local Elasticsearch and Kibana setup for exploring sample events.

This repository is a learning project. The local logging demo can run without AWS. The AWS pieces are an incomplete scaffold and are not currently wired into a working end-to-end deployment.

## What works today

- Terraform defines an S3 bucket, a multi-region CloudTrail trail, a CloudWatch log group, and IAM roles.
- The local Docker Compose stack starts Elasticsearch and Kibana.
- The ingest Lambda handler can parse CloudWatch Logs subscription events and post each log record to Elasticsearch.
- The detector Lambda handler queries Elasticsearch for successful console logins and asynchronously invokes a playbook Lambda.
- The playbook handler contains example actions to stop an EC2 instance or deactivate an IAM access key when matching identifiers are supplied.

## Current gaps

The repository does not yet deploy the Lambda functions or connect CloudWatch Logs to the ingest handler. The detector and playbook are not deployed or connected by Terraform. The Lambda handlers default to \`http://localhost:9200\`; that works only when the process can reach a local Elasticsearch instance. A Lambda running in AWS cannot reach Elasticsearch on your laptop through that address.

The detector currently selects successful console logins and treats any source IP not beginning with \`203.0.113.\` as suspicious. That range is reserved for documentation examples, so this is not a meaningful allowlist. The playbook can make real changes if it receives an EC2 instance ID or IAM user and access key ID. Do not connect this detector to a real account until the rule, permissions, and response flow have been reviewed and tested.

This project currently demonstrates AWS components and handler code, not a production-ready or multi-cloud SOC pipeline.

## Architecture as implemented

\`\`\`mermaid
flowchart LR
    CT[CloudTrail] --> S3[S3 trail storage]
    CT --> CW[CloudWatch Logs]
    CW -. subscription not configured .-> ING[Ingest Lambda handler]
    ING -. HTTP to ES endpoint .-> ES[(Elasticsearch)]
    ES -. query .-> DET[Detector Lambda handler]
    DET -. async invoke .-> PB[Playbook Lambda handler]
    PB -. stop instance or deactivate key .-> AWS[AWS API]
    ES --> KB[Kibana]
\`\`\`

Solid lines show resources declared in Terraform or services started locally. Dashed lines show intended code paths that still need deployment and wiring.

## Run the local demo

Requirements: Docker Desktop with Docker Compose.

From the repository root:

\`\`\`sh
cd multi-cloud-threat-lab/elk
docker compose up -d
\`\`\`

Wait for Elasticsearch to become ready, then index the synthetic sample event:

\`\`\`sh
curl --fail -X POST 'http://localhost:9200/cloudtrail-events/_doc' \
  -H 'Content-Type: application/json' \
  --data-binary @../sample_console_login.json
\`\`\`

Open Kibana at [http://localhost:5601](http://localhost:5601). Create a data view named \`cloudtrail-events*\` and select \`@timestamp\` as the time field. Search for \`eventName: ConsoleLogin\` to see the sample record.

Stop the containers with:

\`\`\`sh
docker compose down
\`\`\`

To also remove the local Elasticsearch data volume, use \`docker compose down -v\`.

The Compose file disables Elasticsearch security for this local demo. Keep the service on your own machine; do not expose these ports to the internet or a shared network.

## Repository map

| Path | Purpose |
| --- | --- |
| \`multi-cloud-threat-lab/infra/main.tf\` | Terraform for CloudTrail, S3, CloudWatch Logs, and IAM roles |
| \`multi-cloud-threat-lab/lambda/ingest_to_es/ingest.py\` | CloudWatch Logs payload decoding and Elasticsearch indexing |
| \`multi-cloud-threat-lab/lambda/detector/detector.py\` | Elasticsearch query and playbook invocation |
| \`multi-cloud-threat-lab/lambda/playbook/playbook.py\` | Example EC2 and IAM response actions |
| \`multi-cloud-threat-lab/elk/docker-compose.yml\` | Local Elasticsearch and Kibana |
| \`multi-cloud-threat-lab/sample_console_login.json\` | Synthetic CloudTrail-style event |

## Safe next steps for an AWS version

1. Replace the example IP check with an explicit detection rule and tests using synthetic events.
2. Add Terraform resources for the Lambda functions, least-privilege execution roles, CloudWatch Logs subscription, and event scheduling or another detector trigger.
3. Configure a reachable, authenticated Elasticsearch endpoint. Store credentials in a managed secret store, not in source control.
4. Make response actions require an explicit approval or dry-run mode until the playbook has been tested against disposable resources.
5. Keep Terraform state, credentials, real CloudTrail data, and generated deployment packages out of Git.
6. Validate the plan and estimated AWS costs before creating resources. Remove lab resources when finished.

## Security and privacy

Use synthetic logs only. Never commit AWS credentials, Terraform state containing account data, customer or employer logs, private keys, or local environment files. Review Git history before publishing if a secret may have been committed; deleting it from the latest commit does not remove it from earlier history. Rotate any live credential that was exposed.

## License

No license is currently specified. Ask the repository owner before reusing this code.
