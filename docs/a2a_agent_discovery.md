import Image from '@theme/IdealImage';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Discover agents in your cloud accounts

<SinceVersion v="1.117.0" />

:::info Beta

Cloud agent discovery is in [beta](./development_stages.md#beta). Its settings, API, and pages can change in new releases.

:::

LiteLLM can list the AI agents in your cloud accounts and show you which ones aren't in LiteLLM yet. This page shows LiteLLM admins how to turn on discovery, connect a cloud account, and add the agents that are missing.

Discovery supports Amazon Bedrock AgentCore, Azure AI Foundry, and Vertex AI Agent Engine.

## How discovery works

You create a read-only key in your cloud and save it in LiteLLM. Every five minutes, LiteLLM uses that key to ask the cloud which agents exist.

For example, suppose that your AWS account has two agents, `billing-agent` and `claims-agent`, and you already added `claims-agent` to LiteLLM. The **Discovered** tab lists both agents. Next to `billing-agent`, it says **Not added**, so you know which one is missing.

LiteLLM uses the key only to list agents. It never uses the key to call an agent, and it never adds an agent for you.

<Image
  img={require('../img/a2a_discovered_agents.png')}
  alt="The Discovered tab, with a row for each cloud agent that shows its account and the matching LiteLLM agent"
  style={{width: '100%', display: 'block', margin: '0'}}
/>

## Before you begin

Make sure that you have the following:

- A LiteLLM proxy admin key.
- A PostgreSQL database connected to LiteLLM.
- The same LiteLLM version on every server, with the database migrations applied.
- Direct network access from every server to the cloud APIs.

Also check the [limitations](#limitations).

## Create a read-only key

In your cloud, create a key that can list agents and do nothing else. Don't give it permission to call agents.

<Tabs groupId="cloud">
<TabItem value="aws" label="AWS">

1. In the AWS console, [create an IAM policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) with the following JSON:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "bedrock-agentcore:ListAgentRuntimes",
           "bedrock-agentcore:GetAgentRuntime"
         ],
         "Resource": "*"
       }
     ]
   }
   ```

2. Create an IAM user and attach the policy to it.
3. Create an access key for the user. Save the access key ID and the secret access key. You need them in the next section.

</TabItem>
<TabItem value="azure" label="Azure">

1. In the Azure portal, [create a custom role](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles) with the following data action:

   ```text
   Microsoft.CognitiveServices/accounts/AIServices/agents/read
   ```

2. Register an application and create a client secret for it.
3. Assign the custom role to the application on your Foundry project.
4. Save the tenant ID, the client ID, and the client secret. You need them in the next section.

</TabItem>
<TabItem value="gcp" label="Google Cloud">

1. In the Google Cloud console, [create a custom role](https://cloud.google.com/iam/docs/creating-custom-roles) with the following permissions:

   ```text
   resourcemanager.projects.get
   aiplatform.reasoningEngines.list
   ```

2. Create a service account and grant it the custom role on your project.
3. Create a JSON key for the service account. You need it in the next section.

</TabItem>
</Tabs>

## Turn on discovery

1. Set environment variables for the key on every LiteLLM server. The following examples show the variable names.
2. In `config.yaml`, add the discovery settings and the key:

<Tabs groupId="cloud">
<TabItem value="aws" label="AWS">

```yaml title="config.yaml"
general_settings:
  enable_resource_discovery: true
  show_discovery_tab: true

credential_list:
  - credential_name: aws-discovery
    credential_values:
      aws_access_key_id: os.environ/DISCOVERY_AWS_ACCESS_KEY_ID
      aws_secret_access_key: os.environ/DISCOVERY_AWS_SECRET_ACCESS_KEY
    credential_info: {}
```

</TabItem>
<TabItem value="azure" label="Azure">

```yaml title="config.yaml"
general_settings:
  enable_resource_discovery: true
  show_discovery_tab: true

credential_list:
  - credential_name: azure-discovery
    credential_values:
      tenant_id: os.environ/DISCOVERY_AZURE_TENANT_ID
      client_id: os.environ/DISCOVERY_AZURE_CLIENT_ID
      client_secret: os.environ/DISCOVERY_AZURE_CLIENT_SECRET
    credential_info: {}
```

</TabItem>
<TabItem value="gcp" label="Google Cloud">

```yaml title="config.yaml"
general_settings:
  enable_resource_discovery: true
  show_discovery_tab: true

credential_list:
  - credential_name: gcp-discovery
    credential_values:
      vertex_credentials: os.environ/DISCOVERY_GCP_KEY_JSON
    credential_info: {}
```

</TabItem>
</Tabs>

3. Restart LiteLLM.

The `enable_resource_discovery` setting starts the scans and the API. The `show_discovery_tab` setting shows the **Discovered** tab in the Admin UI.

## Connect a cloud account

Tell LiteLLM which account to scan, and which key to use. You connect accounts through the API.

1. Set your LiteLLM URL and admin key:

   ```bash
   export LITELLM_BASE_URL="http://localhost:4000"
   export LITELLM_ADMIN_KEY="YOUR_ADMIN_KEY"
   ```

2. Connect the account:

<Tabs groupId="cloud">
<TabItem value="aws" label="AWS">

```bash
curl -X POST "$LITELLM_BASE_URL/v1/agents/discovery/sources" \
  -H "Authorization: Bearer $LITELLM_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "aws-production",
    "provider": "aws_agentcore",
    "credential_name": "aws-discovery",
    "account": "ACCOUNT_ID",
    "region": "REGION"
  }'
```

Replace the following:

- `ACCOUNT_ID`: your 12-digit AWS account number
- `REGION`: the AWS Region to scan, such as `us-east-1`

</TabItem>
<TabItem value="azure" label="Azure">

```bash
curl -X POST "$LITELLM_BASE_URL/v1/agents/discovery/sources" \
  -H "Authorization: Bearer $LITELLM_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "azure-production",
    "provider": "azure_foundry",
    "credential_name": "azure-discovery",
    "account": "FOUNDRY_ACCOUNT",
    "project": "PROJECT_NAME"
  }'
```

Replace the following with values from your Foundry endpoint, `https://FOUNDRY_ACCOUNT.services.ai.azure.com/api/projects/PROJECT_NAME`:

- `FOUNDRY_ACCOUNT`: the first part of the endpoint's address
- `PROJECT_NAME`: the name of the project

</TabItem>
<TabItem value="gcp" label="Google Cloud">

```bash
curl -X POST "$LITELLM_BASE_URL/v1/agents/discovery/sources" \
  -H "Authorization: Bearer $LITELLM_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "gcp-production",
    "provider": "vertex_ai",
    "credential_name": "gcp-discovery",
    "project": "PROJECT_ID",
    "project_number": "PROJECT_NUMBER",
    "region": "REGION"
  }'
```

Replace the following:

- `PROJECT_ID`: your Google Cloud project ID
- `PROJECT_NUMBER`: your project number, in quotation marks
- `REGION`: the region to scan, such as `us-central1`

</TabItem>
</Tabs>

The first scan starts right away. To scan another region or project, connect it as another account.

LiteLLM scans every 300 seconds. To change that, add `interval_seconds` to the request, with a value from 60 to 604800.

## Find missing agents

1. In the Admin UI, go to **Agentic** > **Agents**, and then click the **Discovered** tab.
2. To see only the agents that are missing, click **Filters**, set **Status** to **Not added**, and then click **Apply Filters**.

You can also filter by cloud and by account.

The **LiteLLM agent** column shows one of the following values:

| Value | Meaning |
|-------|---------|
| An agent or model name | LiteLLM already has this agent. A **Model** tag means that you added it as a model. |
| **Not added** | LiteLLM doesn't have this agent, or can't recognize it. |
| **Couldn't check** | LiteLLM couldn't read its own list of agents. |

LiteLLM can't recognize an agent that you added through another gateway's address, or through a wildcard model such as `bedrock/*`. Those agents show **Not added**.

View-only admins can see the **Discovered** tab but can't change anything. Other users don't see it.

## Add an agent

1. On the **Discovered** tab, find the agent and click **Add**.
2. In the **Add agent** window, check the name. If LiteLLM might already have the agent, the window tells you which one to check.
3. Optional: For **Credential**, select a saved credential that has permission to call the agent. The list leaves out the credentials that you use for discovery and the ones saved for another cloud provider.
4. Click **Add agent**.

<Image
  img={require('../img/a2a_add_discovered_agent.png')}
  alt="The Add agent window, with the agent's name and an optional credential"
  style={{width: '100%', display: 'block', margin: '0'}}
/>

If you don't select a credential, LiteLLM still adds the agent. When someone calls it, LiteLLM uses the server's own cloud access, if the server has any.

To set anything else, such as the agent's description, click **More options** before you select a credential.

## Control who can call an agent

Adding an agent doesn't limit who can call it. By default, a LiteLLM key can call every agent if neither the key nor its team has agent rules.

To block agents until you give access, add the following setting to `config.yaml`. It doesn't apply to proxy admins.

```yaml title="config.yaml"
general_settings:
  agent_access_default_deny: true
```

To give a team or a key access to an agent, see [Agent access](./proxy/access_management/agents.md).

## Manage scans

In the Admin UI, on the **Discovered** tab, you can do the following:

- To scan every connected account now, click the refresh button above the table.
- To scan, pause, or resume one account, click **Cloud accounts**, and then open the menu next to the account.
- To stop or restart all scans, click **Cloud accounts**, and then use the **Scanning** switch.

When scanning is off, you can still see the last list.

<Image
  img={require('../img/a2a_discovery_accounts.png')}
  alt="The Cloud accounts panel, with the Scanning switch and the status of each account"
  style={{width: '100%', display: 'block', margin: '0'}}
/>

### Pause or remove an account with the API

1. Get the account's `source_id` and `revision`:

   ```bash
   curl "$LITELLM_BASE_URL/v1/agents/discovery/sources" \
     -H "Authorization: Bearer $LITELLM_ADMIN_KEY"
   ```

2. Change the account's state:

   ```bash
   curl -X PATCH "$LITELLM_BASE_URL/v1/agents/discovery/sources/SOURCE_ID" \
     -H "Authorization: Bearer $LITELLM_ADMIN_KEY" \
     -H "Content-Type: application/json" \
     -d '{"revision": REVISION, "state": "STATE"}'
   ```

   Replace the following:

   - `SOURCE_ID` and `REVISION`: the values from the previous step
   - `STATE`: `paused` to pause the account, `active` to resume it, or `retired` to remove it

To stop every scan with the API, send a `POST` request to `/v1/agents/discovery/stop`. To start them again, send one to `/v1/agents/discovery/resume`.

## Troubleshoot

If a scan fails, LiteLLM keeps the last list and tries again. To see the reason, click **Cloud accounts**.

| Problem | What to do |
|---------|------------|
| **Access denied** | Check that the saved key still exists and has the [permissions to list agents](#create-a-read-only-key). In Azure, a new role can take several minutes to apply. |
| **Paused: scan keeps crashing** | The scan crashed three times in a row. Check the LiteLLM logs, and then resume the account. |
| **Paused: too many agents** | The account has more agents than a scan can hold. Reduce the number of agents, and then resume the account. |
| An agent is missing from the list | The agent might no longer be in your cloud. To check, set the **Status** filter to **Removed from cloud**. LiteLLM deletes removed agents from the list after 30 days. |
| Discovery returns a 503 error | The database migrations haven't run. Run them, and then try again. |
| Discovery stays off | If `DATABASE_URL` uses `sslmode=verify-ca` or `sslmode=verify-full`, also set `sslrootcert`. |

## Limitations

- Discovery works only with saved keys. It doesn't support AWS roles, Google workload identity, or the server's own cloud access.
- Discovery doesn't support Azure Government or Azure China.
- Discovery doesn't use `HTTPS_PROXY` or a private certificate authority, and it doesn't run on the FIPS image.
- A scan stops after five minutes. That's enough time for about 800 AgentCore agents, or 15,000 Foundry or Vertex AI agents.
- You can't manage discovery through the [Global Control Plane](./proxy/global_control_plane.md) API. Use the Admin UI or the API of the proxy that runs discovery.

## Turn off discovery

Remove `enable_resource_discovery` and `show_discovery_tab` from `config.yaml`, and then restart LiteLLM. LiteLLM keeps your connected accounts in the database.

:::warning

If you use `--use_prisma_db_push`, set `DISABLE_SCHEMA_UPDATE=true` before you go back to an older LiteLLM version. Otherwise, the older version deletes your connected accounts. If `config.yaml` has `general_settings.disable_prisma_schema_update`, set it to `true` too, because it overrides the environment variable.

:::
