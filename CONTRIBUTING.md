# CONTRIBUTING

Contributions are always welcome, no matter how large or small. Before contributing,
please read the [code of conduct](CODE_OF_CONDUCT.md).

## Setup

1. Install Visual Studio 2022+ on your system (Community Edition should be fine): https://www.visualstudio.com/
1. Fork the repo: https://github.com/AquaticInformatics/aquarius-sdk-net

## Building

Either build from within Visual Studio, or run `dotnet build src` from the root of the repo.

## Testing

The NUnit-based test suite can be run from with Visual Studio.

### Samples API integration tests

`SamplesApiIntegrationTests` in the `Aquarius.Client.IntegrationTests` project
sends real requests to an AQUARIUS Samples API, separate from the unit tests.
The fixture is marked `[Explicit]`, so normal test runs do not execute it.
An explicit name filter that matches this fixture, including a broad namespace
filter, can select it for execution.
Set `SAMPLES_CLIENT` to the server URL and `SAMPLES_TOKEN` to an API token
with permission to read activities and create/update sampling locations,
field visits, and activities. Use a non-production test server.

Run the fixture explicitly with the Bash script (from the repository root):

```sh
bash src/test_samples_integration.sh
```

## Releases

GitHub Actions builds and tests pull requests and pushes to `develop` without
publishing. These builds produce `0.0.0-ci.<run-number>` packages as workflow
artifacts.

To release, push an unused `vMAJOR.MINOR.PATCH` tag on a commit already merged
to upstream `develop`. Here, `origin` is your personal fork and `upstream` is
`https://github.com/AquaticInformatics/aquarius-sdk-net.git`. For example:

```powershell
git fetch upstream develop
git tag v26.3.4 <commit-sha>
git push upstream v26.3.4
```

The tag is the only release version source. For a new quarter, choose a tag such
as `v26.4.0`, followed next quarter by `v27.1.0`. No version file or bump job is
needed. Each tag builds and tests before publishing. Release tags must be pushed
to `upstream`, not your fork.

Before the first release, configure a NuGet trusted publishing policy for owner
`AquaticInformatics`, repository `aquarius-sdk-net`, workflow filename `build.yml`,
and environment `nuget`. Scope it to `Aquarius.SDK` and `Aquarius.SDK.Legacy`.
The policy must belong to an account or organization that owns both packages.
The workflow uses NuGet user `OpenSourceAquatics`; set the GitHub Actions variable
`NUGET_USER` if the policy uses a different username.

Create the GitHub environment `nuget` and restrict its deployment tags to `v*`.
Disable the old AppVeyor project and replace any required AppVeyor status checks
with the GitHub Actions `build` check before merging this migration. Revoke the
old publishing API key in NuGet; deleting the AppVeyor configuration does not
revoke it.

The workflow publishes both packages using short-lived OIDC credentials and
creates a GitHub release containing the packages. No stored NuGet API key or
additional GitHub token is required. If publishing fails after tagging, rerun
the failed jobs to retry the same version rather than moving the tag.

## Pull Requests

We actively welcome your pull requests.

1. Fork the repo, with your fork as `origin` and the official repository as `upstream`.
2. Create your branch from `upstream/develop` and push it to `origin`.
3. If you've added code that should be tested, add tests.
4. Ensure the test suite passes and open a PR from your fork to upstream `develop`.

## License

By contributing to the Aquarius SDK, you agree that your contributions will be licensed
under its [AGPLv3 license](LICENSE.txt).
