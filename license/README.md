# AutoShop · Device authorization

This folder contains the public authorization list for AutoShop client builds.

- `devices.json` contains a versioned list of pseudonymous device hashes, statuses and expiration times in UTC.
- `devices.sig` is the binary RSA-PSS signature over the exact bytes of the JSON file, using SHA-256 and a 32-byte salt.
- `public-key.pem` is the verification key. Clients pin the verification key when built.

An empty list grants no device access. The client must verify the registry before accepting new orders. Device IDs, session codes and API credentials should never be posted to issues or pull requests.
