# Accessing Images via CLI (Command Line)

To pull images via a terminal or automation pipeline, you cannot use your **Choreo Labs Account Credentials** as previously. You must use a **User Token or a Service Token** generated from the Choreo Labs Support Portal.

## Network Requirements

The Choreo Labs Container Registry uses a Content Delivery Network (CDN) to serve image content. When you pull an image, authentication and manifest requests are served by `registry.wso2.com`, while the image layers are downloaded from `registry-cdn.wso2.com`.

If your environment restricts outbound network access through a firewall or proxy, allow HTTPS (port 443) traffic to both of the following domains:

* `registry.wso2.com`
* `registry-cdn.wso2.com`

!!! Note
    If only `registry.wso2.com` is allowed, logging in and listing repositories will succeed, but image pulls will fail while downloading layers.


## Prerequisites: Generate a Token

*Note: This is done in the Choreo Labs Support Portal, not the Registry Portal.*

1. Log in to the **Choreo Labs Support Portal**.  
2. Navigate to **Settings \> Registry Tokens**.  
3. Click **Generate Token** and provide a descriptive name (e.g., "Jenkins-Pipeline-Token").  
4. **Important:** Copy the **Token Name** and **Token Secret** immediately. The secret is shown only once.  
   
Please refer to the [Registry Token Management](registry-token-management.md) section for additional information.

### Tokens for Automated Pipelines

The steps above generate a **user token**, which is tied to your own portal account and suits interactive use from your terminal.

For a CI/CD pipeline, use a **service token** instead. A service token is issued for a service account that has no Support Portal access of its own, so the pipeline does not depend on an individual's portal account:

1. Ask a project administrator to generate a **service token** for the service user the pipeline runs as. See [Generate Service Token](registry-token-management-admin.md#generate-service-token).
2. Store the **Token Secret** as a secret in your pipeline. It is displayed only once, when the token is generated.
3. Use the **Token Name** and **Token Secret** as the username and password in the `docker login` or `harbor login` commands below.

A service token remains valid until it is revoked or the subscription expires, rather than expiring on a fixed schedule. See [Understanding Tokens](understanding-tokens.md) for how the two token types differ.

!!! Note
    Re-generating a token's secret immediately invalidates the previous secret. Update every pipeline that uses the token at the same time, otherwise image pulls from those pipelines start failing with an authentication error.

## Docker CLI

The Docker CLI is the standard method for authenticating and pulling images from the Choreo Labs Container Registry. Use this method for straightforward image pull operations.

### **Login**

Open your terminal and run the login command using the credentials generated above.

* **Username:** Your generated **Token Name**.
* **Password:** Your generated **Token Secret**.

```bash
docker login registry.wso2.com
# When prompted for Username: Paste your Token ID
# When prompted for Password: Paste your Token Secret
```

*Alternatively, in a single line:*

```bash
docker login registry.wso2.com -u '<Your_Token_ID>' -p '<Your_Token_Secret>'

e.g : docker login registry.wso2.com -u 'robot$example-token' -p 'top_secret'
```

### **Pull an Image**

After logging into the container registry successfully, you can pull images from the product repositories to which you are subscribed. i.e.:

```bash
docker pull registry.wso2.com/wso2-apim/am:4.5.0-alpine
```

!!! Note
    The Docker CLI does not support querying or listing available tags in a repository. If your use case requires programmatically discovering the latest image tag, use the [Harbor CLI](#harbor-cli) instead.

## Harbor CLI

Choreo Labs container registry is powered by the open source project, [Harbor](https://goharbor.io/). Therefore, the Harbor CLI can be used to access the registry too. It suits automated workflows and CI/CD pipelines which need more control. It provides capabilities such as browsing repositories, querying artifacts, filtering, and discovering the latest available image tags within your subscribed projects.

The Harbor CLI can be installed by following the [installation guide](https://github.com/goharbor/harbor-cli#install). The Choreo Labs Container Registry supports repository and artifact operations via the Harbor CLI. For more information refer to the [Harbor CLI documentation](https://github.com/goharbor/harbor-cli).

!!! note
    The [jq](https://jqlang.org) command-line tool is also required to parse the JSON output from Harbor CLI commands.

### **Login**

```bash
harbor login registry.wso2.com -u '<Your_Token_ID>' -p '<Your_Token_Secret>'

e.g : harbor login registry.wso2.com -u 'robot$example-token' -p 'top_secret'
```

### **Listing Artifacts and Tags**

To list all artifacts in a repository filtered by a specific major version:

```bash
harbor artifact list <project>/<repository> \
  -q "tags=~<major-version>." \
  -s '-push_time' \
  -n 100 \
  -o json | jq -r '.Payload[].tags[].name' \
  | grep -E '^<major-version>\.[0-9]+\.[0-9]+\.[0-9]+$' \
  | sort -V
```

For example:

```bash
harbor artifact list wso2-apim/am -q "tags=~4." -n 100 -o json | jq -r '.Payload[].tags[].name' | grep -E '^4\.[0-9]+\.[0-9]+\.[0-9]+$' | sort -V
```

### **Finding the Latest Tag**

To programmatically identify the latest pinned image tag for a given major version:

```bash
harbor artifact list <project>/<repository> \
  -q "tags=~<major-version>." \
  -s '-push_time' \
  -n 100 \
  -o json | jq -r '.Payload[].tags[].name' \
  | grep -E '^<major-version>\.[0-9]+\.[0-9]+\.[0-9]+$' \
  | sort -V \
  | tail -1
```

For example:

```bash
harbor artifact list wso2-apim/am -q "tags=~4." -n 100 -o json | jq -r '.Payload[].tags[].name' | grep -E '^4\.[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1
```
