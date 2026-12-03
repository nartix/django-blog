# Vault Agent on OVH

The production Compose deployment uses AppRole `django-blog-ovh-production`
on the standard `approle` auth mount. The role has the
`django-blog-ferozfaiz-com` policy. Vault Agent logs in with the RoleID and
SecretID files, renews its session, and can log in again when needed. The
credential files stay available across Agent and host restarts.

## Prepare the deployment

Use the production Vault address in the Compose environment or in the
repository root's local `.env` file.

```dotenv
VAULT_ADDR=https://vault.example.com
```

Provision the deployment's existing RoleID and its SecretID through your
credential delivery process. Store them as `credentials/role-id` and
`credentials/secret-id` at the repository root, with the directory set to
`0700` and the files to `0600`. Compose mounts both files read-only in the
Agent. The files are excluded from Git and the image build context.

## Redeploy on OVH

Run from this checkout and keep the Compose project name `django-blog` to
reuse its existing containers, network, and in-memory volume.

```sh
docker compose -p django-blog -f docker-compose.prod.yml config --quiet
docker compose -p django-blog -f docker-compose.prod.yml build django
docker compose -p django-blog -f docker-compose.prod.yml up -d --no-build --pull never
docker compose -p django-blog -f docker-compose.prod.yml ps
```

The Agent's health check requires both rendered files. The Django, Celery,
and Kafka entrypoints also wait up to 180 seconds for both files. That check
runs when Docker restarts the containers after a reboot, including when
Compose is absent during boot.

```sh
docker compose -p django-blog -f docker-compose.prod.yml logs --tail=30 vault-agent
curl -fsS -o /dev/null -w 'Projects HTTP %{http_code}\n' https://ferozfaiz.com/projects/
```

The Agent should report successful authentication and the Projects page
should return HTTP 200. For an AppRole SecretID rotation, deliver the new
file, then recreate the Agent so Docker remounts it. Verify a fresh login
before revoking the old SecretID by its accessor.

```sh
docker compose -p django-blog -f docker-compose.prod.yml up -d --no-deps --force-recreate vault-agent
```
