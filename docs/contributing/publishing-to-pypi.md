# Publishing to PyPI

[Back to Library Contributions](./library-contributions.md)

Nine Artie packages are published to PyPI. This page covers all of them, because the setup
is shared:

| Package                | Repository     | Release tag              |
|------------------------|----------------|--------------------------|
| `artie-util`           | ArDK           | `artie-util-v<version>`  |
| `artie-service-client` | ArDK           | `artie-service-client-v<version>` |
| `artie-tooling`        | ArDK           | `artie-tooling-v<version>` |
| `artie-i2c`            | ArDK           | `artie-i2c-v<version>`   |
| `artie-gpio`           | ArDK           | `artie-gpio-v<version>`  |
| `artie-can`            | ArDK           | `artie-can-v<version>`   |
| `artietool`            | ArtieTool      | `v<version>`             |
| `artiecli`             | ArtieCLI       | `v<version>`             |
| `artieworkbench`       | ArtieWorkbench | `v<version>`             |

Publishing is done by CircleCI, using PyPI's
[trusted publishing](https://docs.pypi.org/trusted-publishers/): there is no API token
stored anywhere. Each package has a trusted publisher on PyPI (and one on TestPyPI) that
names a CircleCI project, and when a job in that project runs `twine upload`, twine trades
CircleCI's OIDC token for an upload token that lasts a few minutes.

## Releasing a package

1. Bump the version and merge it to `main`.
    - An ArDK library's version is `version` in `libraries/<name>/pyproject.toml`.
    - Artie Tool, Artie CLI and Artie Workbench take theirs from the `VERSION` file at the
      repository root (which is also their image version).
2. Tag the merge commit and push the tag:

    ```bash
    git tag artie-can-v0.1.1 && git push origin artie-can-v0.1.1
    ```

3. The tag starts the `pypi-release` workflow:
    1. builds the distributions (for `artie-can`, wheels for x86_64 and aarch64)
    2. checks the tag's version is exactly the package's version, and stops if not
    3. uploads to TestPyPI
    4. installs the package back from TestPyPI into a fresh virtual environment
    5. **waits for approval** - open the workflow in CircleCI and approve `approve-pypi`
    6. uploads the same files to PyPI

A PyPI version can never be uploaded twice, even after it is deleted, so look at what
TestPyPI got before approving. If something is wrong, fix it and release the next version.

Packages depend on one another, so when several change together, release them in this
order, waiting for each to reach PyPI before tagging the next:

1. `artie-util`
2. `artie-service-client`, `artie-i2c`, `artie-gpio`
3. `artie-tooling`
4. `artie-can` (no Artie dependencies; any time)
5. `artiecli`, `artietool`
6. `artieworkbench`

## One-time setup

Already done once for the project; this is here for when it has to be redone or extended to
a new package.

### CircleCI

1. Every repository above must be followed in CircleCI (Projects -> Set Up Project).
2. Create a context named `pypi-publish` (Organization Settings -> Contexts). It holds no
   variables; it exists so that the trusted publishers can require it. Restrict it:
    - to the projects ArDK, ArtieTool, ArtieCLI and ArtieWorkbench, and
    - with the expression `not job.ssh.enabled` - PyPI refuses tokens from a job rerun with
      SSH, so this makes that failure happen up front.
3. Note these IDs, which the trusted publishers need:
    - **Organization ID**: Organization Settings -> Overview.
    - **Project ID**: the project's Project Settings -> Overview.
    - **Pipeline definition ID**: the project's Project Settings -> Project Setup.
    - **Context ID**: Organization Settings -> Contexts -> `pypi-publish`.

### PyPI and TestPyPI

They are separate sites with separate accounts, and both require two-factor
authentication.

On each site, for each package, add a **pending publisher** (Your account -> Publishing)
of type CircleCI, with the package name and the IDs above, using the Project ID and
pipeline definition ID of the repository the package lives in. Set the context ID, so that
only the two upload jobs - the only jobs given that context - can publish. Leave the VCS
ref empty, since releases come from tags with varying names.

A pending publisher turns into an ordinary one when the first upload creates the project,
so the first release goes through CI like every other. Pending publishers do not reserve a
name: until the first upload, anyone can still register it.

## When it goes wrong

* **"does not match VERSION" / "No sdist and wheel of ... were built"**: the tag and the
  package's version disagree. Delete the tag (`git push --delete origin <tag>`), fix
  whichever is wrong, and tag again.
* **The TestPyPI or PyPI upload is refused with an OIDC or trusted-publisher error**: one of
  the publisher's IDs is wrong, or the job did not run in the `pypi-publish` context. The
  error from PyPI says which claim did not match.
* **The PyPI upload failed after TestPyPI succeeded**: rerun the workflow from failed. The
  TestPyPI upload skips files it already has.
* **Pull requests from forks** never get OIDC tokens, and release workflows run only for
  tags, so neither can publish.

[Back to Library Contributions](./library-contributions.md)
