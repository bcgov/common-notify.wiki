# Initial Setup

The api gateway has been setup using these instructions: https://developer.gov.bc.ca/docs/default/component/aps-infra-platform-docs/how-to/gwa-install

## dev gateway

Gateway ID: gw-fe8c5, display name: coco-notify-gateway

Gateway is available here: https://coco-notify-gateway.dev.api.gov.bc.ca/

# Login

`gwa login`

# Get gateway status

`gwa status`

# Make changes to config

`gwa apply`

e.g. `gwa apply -f .api-gateway/gw-config-dev.yaml`