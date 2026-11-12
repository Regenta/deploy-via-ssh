# deploy-via-ssh
GitHub Action to deploy build files to a server via SSH

Each deploy is uploaded into a fresh release directory and goes live with an
atomic symlink switch, so visitors never see a half-uploaded state.

```
<deployment-path>/
├── releases/20261112151500/   # one directory per deploy, newest keep-releases kept
├── shared/                    # persists across deploys (shared-paths)
└── current -> releases/20261112151500
```

## Usage

```yaml
- uses: Regenta/deploy-via-ssh@v2
  with:
    ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}
    ssh-known-hosts: ${{ secrets.SSH_KNOWN_HOSTS }}   # output of `ssh-keyscan <host>`
    ssh-host: example.com
    ssh-user: deploy
    deployment-path: www/my-app
    shared-paths: .env.local var/log public/uploads
    pre-deploy-commands: composer install --no-dev --optimize-autoloader
    post-deploy-commands: sudo systemctl reload php8.3-fpm
```

- `pre-deploy-commands` run inside the new release before it goes live; a failure aborts the deploy and `current` stays untouched.
- `post-deploy-commands` run in `current/` after the switch.
- A `shared-paths` entry missing from `shared/` is seeded from the first release that ships it; otherwise create it on the server yourself.
- The server needs a POSIX shell and GNU coreutils (any Linux).

## Upgrading from v1

1. Point the web server's document root at `<deployment-path>/current/...` instead of `<deployment-path>/...`.
2. Move persistent files (`.env.local`, uploads, logs) into `<deployment-path>/shared/` and list them in `shared-paths`.
3. PHP: OPcache and the realpath cache keep the old path after the switch. With nginx use
   `fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;` and
   `fastcgi_param DOCUMENT_ROOT $realpath_root;`, and reload php-fpm (or reset OPcache) in `post-deploy-commands`.
