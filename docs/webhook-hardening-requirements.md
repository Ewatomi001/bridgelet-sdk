# Webhook hardening requirements

Target behaviour for the webhooks module. This is a specification, not a record of what is implemented.

## Destination URLs (#1242)

- Accept `https` only, and reject `localhost` and its subdomains.
- Reject loopback, private, link-local and cloud metadata addresses, for example `169.254.169.254`.
- Check the resolved IP at delivery time as well, so DNS changes cannot bypass validation.
- Do not follow redirects to an address that would fail these rules.

## Listing (#1241)

- `GET /webhooks` should accept `limit` and `offset`, consistent with the accounts list endpoint.

## Sweep events (#1240)

- A successful redemption triggers `sweep.completed` once; a failed one triggers `sweep.failed` once.
- A single redemption never triggers both.

## Integration coverage (#1239)

Run against a real test repository rather than a mocked service:

1. Create a webhook, then find it in the list.
2. Update it and read the change back.
3. Delete it and confirm it is no longer listed.
