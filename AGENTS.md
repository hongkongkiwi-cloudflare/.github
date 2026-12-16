# Organisation profile repository

This repository controls how the Hongkong Kiwi Cloudflare Apps organisation appears on GitHub. `profile/README.md` is shown on the organisation page. `README.md` is the copy shown inside this repository. Keep the two files identical.

## Audit repositories

Start with the full organisation listing:

```sh
gh api orgs/hongkongkiwi-cloudflare/repos --paginate \
  -q '.[] | [.full_name, (.private|tostring), (.description // ""), ((.topics // [])|join(",")), (.fork|tostring)] | @tsv'
```

For every public repository, read its `README.md`, metadata and current state. Add or update one row in the catalogue table in both README files:

- Format: `| **[Name](https://github.com/hongkongkiwi-cloudflare/<repo>)**<br/><sub>Area</sub> | One plain sentence on what it gives you. | \`Tech\` ... |`.
- Mark unfinished projects with `· in development` in the sub-label.
- Update the platform table when a project adds a new Cloudflare service layer.
- Update "Standing on shoulders" when a project is a fork, port or independent implementation.
- Do not link private repositories from the public catalogue. Mention them by name only, marked in development, or leave them out.
- Check every link. A missing repository returns 404:

```sh
curl -s -o /dev/null -w '%{http_code}\n' https://github.com/hongkongkiwi-cloudflare/<repo>
```

## Metadata standard

Every repository in the organisation gets:

- Name: `cf-<product>`, lowercase with hyphens.
- Description: one plain sentence, no emoji and no hype. Say what the project is and what runs it.
- Topics: 5 to 10 lowercase kebab-case tags for the product, stack and deployment target.
- Homepage: the official site or live demo when one exists.
- License: confirmed from `LICENSE` or the upstream project. Do not choose a licence for the owner.
- README: project name and one sentence first, a quick start with a clone URL from this organisation, deployment steps with secrets kept in Wrangler or platform secrets, and licence plus upstream credits. No local paths such as `/Users/<name>/` or `~/Development/...` and no personal email addresses.

Update metadata with `gh api`:

```sh
gh api --method PATCH repos/hongkongkiwi-cloudflare/<repo> \
  -f description='One plain sentence about the project.'

gh api --method PUT repos/hongkongkiwi-cloudflare/<repo>/topics \
  --input - <<'EOF'
{"names":["cloudflare-workers","self-hosted"]}
EOF
```

Read the result back to confirm both fields:

```sh
gh api repos/hongkongkiwi-cloudflare/<repo> \
  -q '[.full_name, .description, ((.topics // [])|join(","))] | @tsv'
```

## Fork rules

Forks stay close to upstream and use upstream sync workflows. Edit repository metadata and topics freely. Do not edit an upstream README unless the change is needed for this organisation, because upstream merges will conflict. Fix local paths and dead clone URLs in repositories maintained here directly.

## Commit rules

Keep commits scoped to one change and use plain imperative subjects. Commit with a GitHub noreply address, never a personal email. Push to `main` after checking the changed Markdown links and the metadata output.
