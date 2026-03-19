# Install GCP CLI

<https://docs.cloud.google.com/sdk/docs/install-sdk>

```sh
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-darwin-arm.tar.gz
tar -xf google-cloud-cli-darwin-arm.tar.gz
./google-cloud-sdk/install.sh
```

## Configure GCP CLI

```sh
gcloud init
```

## Login to GCP

```sh
gcloud auth application-default login
```

## Connect to VM Instance

```sh
gcloud compute ssh --project={project id} --zone={zone} {instance name}
gcloud compute ssh --zone "us-central1-a" "dig-instance-20250327-075510-large3-aiteam" --project "time-data-241616"
```

## Get gcloud Configuration Lists

```sh
gcloud config configurations list
```

## Activate a Particular Configuration

```sh
gcloud config configurations activate [CONFIG_NAME]
```

## Create a New Configuration

```sh
gcloud config configurations create [NEW_CONFIG_NAME]
```

## Set Configuration Properties

```sh
gcloud config set project [PROJECT_ID]
gcloud config set compute/region [REGION]
gcloud config set compute/zone [ZONE]
gcloud config set account <email>
```

## Retrieve GCP Cloud Secrets

```sh
gcloud secrets versions access latest --secret=[SECRET NAME]
```

## Copy a File from GCS to Local

```sh
gsutil cp gs://surrounding-stories-kg-processing-artifacts/development/seeding_run/v1.3/april_run_init_200k_pr278/entity_cache/graph_v1.3.pkl .
```

## Copy a File from Local to GCS

```sh
gsutil cp batched_processing/dev_data_20250320_ap_stat_filtered.parquet "gs://surrounding-stories-kg-processing-artifacts/test_inputs/200kProcessing"
```

## Copy a Local File to Compute Instance

```sh
gcloud compute scp ~/Downloads/trial.py shamik@comfyvm:~/comfy --zone=us-central1-a
```

## Docker Pull from Google Artifacts

```sh
docker pull --platform linux/amd64 us-central1-docker.pkg.dev/realclearcrime/sample-repo/asknews:latest
```

## Print Auth Token

```sh
gcloud auth print-identity-token | pbcopy
```

## Create a New Bucket with 1 Day Retention Period

```sh
gsutil mb -c standard -l us-central1 --retention 1d gs://dataflow-temp
```

## List All Active Dataflow Jobs

```sh
gcloud dataflow jobs list --status active
```

## List All Active Dataflow Jobs in JSON Format

```sh
gcloud dataflow jobs list --status active --format=json
```

## List All Active Dataflow Jobs, Extract ID

```sh
gcloud dataflow jobs list --region us-central1 --status active --format="value(id)"
```

## List All Active Dataflow Jobs, Extract Job ID and Cancel

```sh
gcloud dataflow jobs list --region us-central1 --status active --format="value(id)" | xargs gcloud dataflow jobs cancel --region us-central1
```

## Configure Docker to Use gcloud as Credential Helper for Artifact Registry

```sh
gcloud auth configure-docker us-central1-docker.pkg.dev
gcloud auth configure-docker \
    us-docker.pkg.dev
```

## Verify Authentication

```sh
gcloud auth list
```

## Check All Compute Instances

```sh
gcloud compute instances list
```

## Stop Instance

```sh
gcloud compute instances stop redis-jump-host --zone=us-east1-b
```

## Start Instance

```sh
gcloud compute instances start redis-jump-host --zone=us-east1-b
```

## Connect to the Instance

```sh
gcloud compute ssh redis-jump-host --zone=us-east1-b -- -N -L 6379:10.70.96.4:6379
```

## Create Instance Without Public IP

```sh
gcloud compute instances create redis-jump-host \
    --project={project-name} \
    --zone=us-east1-b \
    --machine-type=e2-micro \
    --no-address \
    --maintenance-policy=TERMINATE \
    --provisioning-model=SPOT \
    --tags=redis-jump-host
```

## Create Instance with Public IP

```sh
gcloud compute instances create redis-jump-host \
    --project={project-name} \
    --zone=us-east1-b \
    --machine-type=e2-micro \
    --maintenance-policy=TERMINATE \
    --provisioning-model=SPOT \
    --tags=redis-jump-host
```

## Run Claude Code with GCP

<https://code.claude.com/docs/en/google-vertex-ai>

```sh
export CLAUDE_CODE_USE_VERTEX=1
export CLOUD_ML_REGION=global
export ANTHROPIC_VERTEX_PROJECT_ID={project-id}
```
