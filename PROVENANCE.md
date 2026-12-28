# Verifying the release

The private GitLab pipeline records an in-toto statement with the source commit, lockfile digest, build job and SHA-256 digests for the three plugin files. A separate signing job verifies the outputs again and signs the statement with Ed25519. GitHub Actions checks that signature and compares all published files before signing a verification record containing the original signed SLSA v1 statement.

For this release the signed build is a subsequent reproduction of the distributed files. It does not establish the history of the original upload.

Download the three release files into a clean directory along with provenance.json, provenance.pem and provenance.sig from this repository. Check the public key against a previously trusted copy. Then run these commands with OpenSSL 3, jq and GNU coreutils.

```sh
base64 -d provenance.sig > signature
openssl pkeyutl -verify -pubin -inkey provenance.pem -rawin -in provenance.json -sigfile signature
jq -r '.subject[] | .digest.sha256 + "  " + .name' provenance.json | sha256sum -c -
```

The release workflow fails if the version or any digest differs. Maintainers must update the signed statement and signature from the matching CI job before tagging each release. Keep the signing key in the protected signing environment.