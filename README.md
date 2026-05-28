# deploy-via-ssh

GitHub Action to deploy build files to a remote server via SSH using an atomic directory swap, so the old version stays live until the new one is fully extracted.

## How it works

1. Creates a compressed archive of the workspace (excluding configured paths).
2. Uploads the archive to the server's parent directory via `scp`.
3. Extracts it into a temporary directory on the server.
4. Atomically swaps the temp directory into the deployment path (`mv`), minimising downtime.
5. Optionally runs post-upload commands inside the deployment directory.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ssh-private-key` | yes | — | Private SSH key. The matching public key must be authorised on the server. |
| `ssh-host` | yes | — | Hostname or IP address of the remote server. |
| `ssh-user` | yes | — | SSH username used to connect. |
| `deployment-path` | yes | — | Absolute path on the server where files are deployed. |
| `ignored-files` | no | `./.git ./.github ./node_modules ./tests ./.env.local` | Space-separated list of files/directories to exclude from the archive. |
| `post-upload-commands` | no | _(empty)_ | Shell commands to run inside the deployment directory after extraction (e.g. `php artisan migrate`). |

## Usage

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy via SSH
        uses: your-org/deploy-via-ssh@v1
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}
          ssh-host: ${{ secrets.SSH_HOST }}
          ssh-user: ${{ secrets.SSH_USER }}
          deployment-path: /var/www/my-app
          ignored-files: ./.git ./.github ./node_modules ./tests ./.env.local
          post-upload-commands: |
            php artisan migrate --force
            php artisan config:cache
```

## Setup

1. Generate an SSH key pair (if you don't already have a dedicated deploy key):
   ```bash
   ssh-keygen -t ed25519 -C "github-actions-deploy" -f deploy_key
   ```
2. Add the **public key** (`deploy_key.pub`) to `~/.ssh/authorized_keys` on the server.
3. Add the **private key** content as a repository secret named `SSH_PRIVATE_KEY`.
4. Add `SSH_HOST` and `SSH_USER` as repository secrets.

## Security notes

- The private key is installed into the runner's SSH agent for the duration of the job and is not persisted.
- The server's host key is fetched via `ssh-keyscan` and verified before any file transfer.
- All paths passed to the remote shell are quoted to prevent injection.
