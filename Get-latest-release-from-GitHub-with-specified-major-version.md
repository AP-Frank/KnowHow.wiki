Get latest tag from GitHub API and download matching release file. Limit semantic versioning to specific major to not downgrade accidently to lower version hotfix or upgrade to new major version with breaking changes (like downloading 'latest' would result in).

Requirement: command-line JSON processor `apt install jq`

```bash
TAGS=$(curl -L https://api.github.com/repos/pterodactyl/panel/releases -s | jq -r .[].tag_name)
TAG=$(grep '^v1\.[0-9]*\.[0-9]*$' -m1 <<< $TAGS)
FUTURE=$(grep '^v[2-9]\.[0-9]*\.[0-9]*$' -m1 <<< $TAGS)

if [ -z "$FUTURE" ]
then
echo "Downloading latest version: $TAG"
else
echo "Newer major release available: $FUTURE"
echo "Downloading: $TAG"
fi

curl -L https://github.com/pterodactyl/panel/releases/download/$TAG/panel.tar.gz | tar -xzv
```