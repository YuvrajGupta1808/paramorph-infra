# paramorph-infra

The place for the Google Cloud Platform setup of Paramorph, which will be written as files instead of clicks in a web page. It is part of [Paramorph Studio](https://github.com/YuvrajGupta1808/paramorph-studio), an open-source CAD app (a program for designing parts) for single 3D parts, and a personal project by Yuvraj Gupta.

## Why it is a separate repo

The goal is that every server, database and setting on Google Cloud comes from files, so that the whole setup can be [built again from them](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#limits-to-work-within). The setup will serve several repos, so it belongs to none of them.

## Status

### Works today

No Google Cloud Platform setup yet. Apart from this README and the [plan for test and prod](.plans/test-and-prod/README.md), the repo holds only files that Paramorph repos share, such as the CI workflows (automatic checks on GitHub), the coding rules in `CLAUDE.md` and the template for plans. Paramorph is not online yet.

### Planned

- Describe the database that the server needs.
- Go back to the last good version when a release fails ([REL-6](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#rel-putting-it-online)).
- Put the app online on Google ([REL-1](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#rel-putting-it-online)).

## Run and test

There is nothing to run or test yet. The first code brings its build and test commands in the same pull request. Until then, CI checks only [the pull request itself](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/standards/README.md#the-pipeline).

## How it fits with the other repos

None of these connections exists yet. This is the plan:

- [app](https://github.com/YuvrajGupta1808/paramorph-app): the first thing to go online.
- [identity](https://github.com/YuvrajGupta1808/paramorph-identity) and [server](https://github.com/YuvrajGupta1808/paramorph-server): will run on the setup that this repo describes.

The full list of repos is in [paramorph-studio](https://github.com/YuvrajGupta1808/paramorph-studio/tree/develop#repositories).

## License

[MIT](LICENSE)
