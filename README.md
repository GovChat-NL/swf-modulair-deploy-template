> # ⚠️ NOTE: temporary name
> This repository has the name `swf-modulair-deploy-template` because this is a pilot for a
> modular GovChat. Súdwest-Fryslân started the pilot with the approval of GovChat-NL. If the
> pilot is a success and all parties agree, the name can become `GovChat-NL-deploy-template`.

# swf-modulair-deploy-template

This is the start point for the deploy repository of an organisation. An organisation
makes its own repository from this template **one time**. That repository contains the
decisions of the organisation: which kern, which apps, which versions and which settings.
Rancher Fleet reads that repository and deploys it. Fleet is the part of Rancher that
copies the content of a Git repository to a Kubernetes cluster.

This is one of five repositories that belong together:

| Repository | Function |
|---|---|
| [`swf-modulair-kern`](https://github.com/GovChat-NL/swf-modulair-kern) | The basic chat. |
| [`swf-modulair-app-time`](https://github.com/GovChat-NL/swf-modulair-app-time) | The trial app, and the example of an app. |
| [`swf-modulair-gateway-litellm`](https://github.com/GovChat-NL/swf-modulair-gateway-litellm) | The LiteLLM gateway (optional), and the example of a gateway. |
| [`swf-modulair-manager`](https://github.com/GovChat-NL/swf-modulair-manager) | The `govchat` command, and the rules for an app. |
| **`swf-modulair-deploy-template`** | The start point for a deploy repository (this repository). |

## The rule

Each change is a pull request. A second person approves it. The merge is the deployment.
Nobody changes the cluster manually.

## The files

```
govchat                        starts the govchat command in a fixed version
govchat.yaml                   the environments and the permitted sources
shared/kern.yaml               YOU: settings of the kern for all environments
shared/models.yaml             YOU: the language models and their parameters
shared/branding.yaml           generated from the files in branding/
branding/                      YOU: the logo and the icons
acceptatie/
  kern/
    settings.yaml              YOU: the web address and the ingress of this environment
    kern.yaml                  copy from the kern repository. Do not edit.
    kern-values.yaml           copy from the kern repository. Do not edit.
    generated.yaml             GENERATED. Do not edit.
    fleet.yaml                 GENERATED. Do not edit.
  apps/
    time/
      app.yaml                 copy from the app repository. Do not edit.
      settings.yaml            YOU: the settings of the app (only if the app has settings)
      manifests.yaml           GENERATED. Do not edit.
      fleet.yaml               GENERATED. Do not edit.
    litellm/                   only if you added the gateway. Do not edit.
productie/                     the same structure
lokaal/                        the same structure, for a test cluster on your computer
  kern/
    local-services.yaml        copy from the kern repository: the replacement model and a database. Do not edit.
```

- You write the files with `YOU`.
- The `govchat` command writes all other files.
- A folder in `apps/` means that the app is installed.

The environments are `acceptatie` (namespace `govchat-acc`), `productie` (namespace
`govchat`) and `lokaal`. The template contains the kern and the trial app `time`.

## What you need

- [Node.js](https://nodejs.org) 20 or newer, and `git`.
- For the commands `secrets`, `verify` and `local`: `kubectl`, and `helm` for `local`.
- On Windows: use WSL2.

Run `./govchat --help` to see all commands.

## Make your own repository (one time)

Do not make a fork. Make a copy. After that, there is no connection to this template.

```sh
git clone https://github.com/GovChat-NL/swf-modulair-deploy-template.git govchat-deploy
cd govchat-deploy
rm -rf .git && git init -b main
git remote add origin https://gitea.example.nl/<organisation>/govchat-deploy.git
```

Then:

1. Give the values of your organisation:
   ```sh
   ./govchat init
   ```
   The command asks for the web address of each environment, for the values of Entra ID and Azure OpenAI, and for the name of your model.
2. Look at the ingress settings in `acceptatie/kern/settings.yaml` and `productie/kern/settings.yaml`. Change them for your cluster. Then run `./govchat build`.
3. If you have your own logo: replace the files in `branding/` and run `./govchat branding`. Then run `./govchat build`.
4. Commit and push.
5. Protect the branch `main` on your Git server: a pull request is required, with one approval from a second person.
6. Create the Secrets, for each environment:
   ```sh
   AZURE_MODEL_KEY=... OPENID_CLIENT_SECRET=... ./govchat secrets --env acceptatie
   ```
   Secrets are never in Git.
7. In Rancher, make one Git repository (`GitRepo`) for each environment. Use the branch `main`. Use the path `acceptatie` for the first and `productie` for the second.

In Entra ID, the app registration needs for each environment the redirect URI
`https://<web address>/oauth/openid/callback` and the app roles `govchat-user` and
`govchat-admin`. The roles must be in the ID token (claim `roles`). An account gets access
with one of the two roles; `govchat-admin` also makes the account an administrator.

## The language models

The file `shared/models.yaml` contains the models that your organisation uses. You do not
need to know LibreChat to fill in this file. The template has one model:

```yaml
models:
  - name: gpt-6.1-terra            # the name of the model at the provider
    label: "GovChat standaard"     # the name that a user sees
    deployment: my-terra           # the name of your deployment in Azure
```

**Give the real name of the model in `name`.** Do not give the name of your deployment
there. The chat uses the name to send the correct request for that model. If the name is
incorrect, a model such as `gpt-6.1-terra` refuses each question when an app with tools
is installed.

To change a model or its parameters:

1. Change `shared/models.yaml`.
2. Run `./govchat build`. The command shows the models of each environment. If the file has an error, the command tells you the model and the field.
3. Commit on a branch and open a pull request.

All fields of a model:

| Field | Required | Function |
|---|---|---|
| `name` | Yes | The name of the model at the provider. |
| `label` | Yes | The name that a user sees. Use only letters, digits, spaces, dots, hyphens and apostrophes. The first character must be a letter or a digit. |
| `deployment` | Yes, for Azure | The name of the deployment in Azure. |
| `provider` | No | Only with a gateway: the provider of the model, if it is not Azure. See "Add a gateway". |
| `key` | For a provider that is not Azure | The name of the key of that provider in the Secret of the gateway. Not permitted for an Azure model. |
| `baseUrl` | No | Only for a provider that is not Azure: the address of the provider, if it is not the standard address. |
| `default` | If there is more than one model | `true` for the model that a new conversation uses. |
| `environments` | No | A list of environments, for example `[acceptatie]`. Without this field, the model is in all environments. |
| `parameters` | No | See the table below. |
| `api` | No | `chat` or `responses`. Usually you do not set this. The command selects `responses` for the gpt-6 models with `astra`, `sol`, `terra` or `luna` in the name, and `chat` for all other models. The environment `lokaal` always uses `chat`. |

The parameters of a model:

| Parameter | Values | Function |
|---|---|---|
| `reasoning_effort` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | How much the model thinks before it answers. Not each model accepts each value. |
| `temperature` | 0 to 2 | A lower value gives answers with less variation. |
| `top_p` | 0 to 1 | An alternative for `temperature`. |
| `max_tokens` | A full number larger than 0 | The maximum length of an answer. |

A model with more than one entry:

```yaml
models:
  - name: gpt-6.1-terra
    label: "GovChat standaard"
    deployment: my-terra
    default: true
    parameters:
      reasoning_effort: low
  - name: gpt-4.1
    label: "GovChat snel"
    deployment: my-gpt41
    environments: [acceptatie]
```

- Each model is one selection in the chat. All models have the same instruction and the same tools. These come from the kern and from the apps.
- All Azure models use the Azure resource, the API version and the key that you gave in `shared/kern.yaml` and in the Secret. With a gateway, the chat connects to the gateway, and the gateway uses this connection for the Azure models. `AZURE_BASE_URL` must contain `/openai/deployments/<deployment name>`.
- To test a new model, give it `environments: [acceptatie]`. After the test, remove that line with a second pull request.
- The environment `lokaal` sends each model to the replacement model. To test the gateway on your computer: `./govchat app add litellm --env lokaal` and `./govchat local up`.
- If you delete `shared/models.yaml`, the chat uses the one deployment from `shared/kern.yaml` with the fixed name `govchat-standaard`. A repository that was made before this file was available operates in this way, and it continues to operate.

## Add a gateway (optional)

You do not need a gateway to start. With only Azure models, the chat connects directly to
Azure. Add a gateway when you want models of a different provider, or when an app must use
the language models.

1. Add the gateway to `acceptatie`:
   ```sh
   ./govchat app add litellm --env acceptatie
   ```
   This makes the folder `acceptatie/apps/litellm/`. After this step, all models of
   `shared/models.yaml` go through the gateway in this environment. You do not write a
   configuration for the gateway.

   > [!WARNING]
   > Version 0.4.0 of the `govchat` command has an error. If your settings contain the list
   > `global.librechat.env`, the chat does not get the key of the gateway, and the models do
   > not operate. Version 0.4.1 corrects this. Do not add a gateway to an environment with
   > that list before the file `govchat` uses version 0.4.1 or later.
2. If you want a model of a different provider, add it to `shared/models.yaml`. Give it `environments: [acceptatie]` while `productie` has no gateway:
   ```yaml
     - name: mistral-large-latest
       label: "GovChat Mistral"
       provider: mistral
       key: MISTRAL_API_KEY
       environments: [acceptatie]
   ```
   The providers of the LiteLLM gateway are `azure`, `openai`, `anthropic`, `mistral` and `gemini`. Then run `./govchat build`.
3. Create the Secret of the gateway. Give the key of each provider that is not Azure:
   ```sh
   MISTRAL_API_KEY=... ./govchat secrets --env acceptatie
   ```
   The command also makes the key between the chat and the gateway. For a model that you add later, run the same command again. It adds only the new key.
4. Commit on a branch and open a pull request. After the merge, run `./govchat verify --env acceptatie`. It shows the models that the chat gets from the gateway.
5. To move the gateway to `productie`, run `./govchat promote` and do step 3 for `productie`.

To remove the gateway:

```sh
./govchat app remove litellm --env acceptatie
```

The command deletes the folder of the gateway. If a model or an app needs the gateway, the
command shows `NOT READY` and the cause. Then do these steps:

1. Remove each model with a provider that is not Azure from `shared/models.yaml`.
2. Remove each app that uses the language models (`ai: true`) from that environment.
3. Run `./govchat build`.

After that, the chat connects directly to Azure again, and the repository contains nothing
about the gateway. The Secret of the gateway stays in the cluster. After the deployment,
delete it with the `kubectl` command that `app remove` shows.

Your organisation can also use a different gateway. A gateway is an app. Add it with its
full address, after you put the address in `allowedSources` of `govchat.yaml`. The rules
for a gateway are in `CONTRACT.md` of
[`swf-modulair-manager`](https://github.com/GovChat-NL/swf-modulair-manager).

## Add an app

1. Add the app to `acceptatie`:
   ```sh
   ./govchat app add time --env acceptatie
   ```
   Run `./govchat app list` to see the known apps. For an app that is not in the list, give the full address.
2. If the command shows settings or Secrets, do what the command tells you.
3. Look at the change with `git diff`. Commit on a branch and open a pull request.
4. A second person looks at the pull request and merges it. Fleet deploys the change.
5. Check the environment:
   ```sh
   ./govchat verify --env acceptatie
   ```

## Move a change to production

1. Test on `acceptatie`.
2. Copy the versions to `productie`:
   ```sh
   ./govchat promote
   ```
3. Commit on a branch and open a second pull request. This merge is the release.
4. Run `./govchat verify --env productie`.

To go back to an earlier version, give that version: `./govchat app add time --version v2.0.0 --env productie`.
This is also a pull request.

## Remove an app

```sh
./govchat app remove time --env acceptatie
```

Commit on a branch and open a pull request. After the merge, Fleet deletes all parts of
the app. A Secret that you created for the app stays in the cluster. The command shows how
to delete it.

## Change the version of the kern

```sh
./govchat kern set v0.2.1 --env acceptatie
```

Use `latest` for the newest version. The pull request shows each change in the settings of
the kern.

## Test on your computer

Use a test cluster on your computer (kind, k3d or Rancher Desktop). The environment
`lokaal` uses a replacement model and a local account. Azure and Entra ID are not necessary.

```sh
./govchat local up
./govchat verify --env lokaal
kubectl -n govchat port-forward service/librechat-librechat 3080:3080
```

Go to http://localhost:3080 and make an account. The replacement model always gives the
same answer. It cannot call tools.

To test an app that you are making, add it from its folder:

```sh
./govchat app add ../my-app --env lokaal
./govchat local up
```

To stop: `./govchat local down`.

## The check in a pull request

The file `.github/workflows/check.yml` runs `./govchat check` for each pull request.
Gitea Actions and GitHub Actions can run this file. The check fails if a person changed an
input file and did not run `./govchat build`. It also fails if `shared/models.yaml` has an
error.

## Updates

The kern, the apps and the `govchat` command each have a version. To update, change a
version in this repository. Do not merge with the template.

- The kern: `./govchat kern set <version> --env <environment>`.
- An app: `./govchat app add <name> --version <version> --env <environment>`.
- The command: change the version in the file `govchat`.

## Origin

The settings, the branding and the structure come from the branch `swf/modulairKern` of
`GovChat-NL/GovChat-NL`, commit `7e2474d` (20 November 2026). The licence is not chosen
yet. The proposal is EUPL-1.2. The maintainers of GovChat-NL make the decision.
