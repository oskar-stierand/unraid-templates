# Unraid templates by Oskar Stierand

Templates for [Unraid](https://unraid.net) Community Applications.

| App | What it is |
|---|---|
| [LuNetka](https://github.com/oskar-stierand/LuNetka) | A live map of your home network with monitoring and outage alerts. Website: <https://lunetka.com> |

## Install without Community Applications

Copy `templates/lunetka.xml` to
`/boot/config/plugins/dockerMan/templates-user/my-LuNetka.xml` on the server,
then Docker → **Add Container** → pick **LuNetka** under *Template*.

## Support

Questions and bugs: <https://github.com/oskar-stierand/LuNetka/issues>.

This repository is generated from `deploy/unraid/` of the LuNetka repository
by `tools/unraid_repo_sync.sh`; changes belong there.
