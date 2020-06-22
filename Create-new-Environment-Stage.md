## Variables:
- `<ENV_STAGE_NAME>` – change this to the name of your environment (e.g. `dev`, `staging`, `qa`)

## Configure `.awsboilerplate.json` 

```json
{
  "envConfig": {
    "<ENV_STAGE_NAME>": {
      "hostedZone": {
        "id": "<HOSTED_ZONE_ID>",
        "name": "<DOMAIN_NAME>"
      },
      "certificate": "<APP_CERT_ARN>",
      "cloudFrontCertificate": "<CLOUD_FRONT_CERT_ARN>",
      "domains": {
        "adminPanel": "admin.dev.<DOMAIN_NAME>",
        "api": "api.dev.<DOMAIN_NAME>",
        "webApp": "app.dev.<DOMAIN_NAME>",
        "www": "www.dev.<DOMAIN_NAME>"
      }
    }
  }
}

```

## Run 

```shell script
make deploy-stage-infra ENV_STAGE=<ENV_STAGE_NAME>
```