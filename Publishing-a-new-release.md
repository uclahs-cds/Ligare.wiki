The BL_Python repository contains a [workflow](https://github.com/uclahs-cds/BL_Python/blob/8bcf64726c465c6b2d62b1f97755f6b20de07d3c/.github/workflows/PyPI.yaml) to automatically publish a PyPI package and a GitHub release when tags in a certain format are created.

To trigger the release of a new package, first:

- Update the root version in [src/__init__.py](https://github.com/uclahs-cds/BL_Python/blob/main/src/__init__.py)
- Update the root [CHANGELOG](https://github.com/uclahs-cds/BL_Python/blob/main/CHANGELOG.md)
- Update any versions in the appropriate package's `__init__.py` file with the appropriate semantic version bump
- Update each changed package's CHANGELOG

Once these changes are made (and an associated PR is merged into `main`), create a new tag for each changed page **and** the root package:

- The tag must start with `BL_Python`.
- The tag must end with a `-v` followed by a semantic version, e.g., `-v1.0.0`
  - The version must reflect the same version in the package's `__init__.py` file. This is not enforced at the moment.
- The name of the package must follow `BL_Python`. and precede the version, e.g., `BL_Python.web-v1.0.0`
- The name of the package must be the equivalent of the directory name under the `src/` directory for whichever package the tag is for
  - The package name for the root repository must be `all`

`BL_Python.all` **must** be updated when another package changes.

It is suggested to push tags individually and wait for the publish workflow to finish for each one, as the workflow may not be triggered in parallel.

![Release workflow](https://raw.githubusercontent.com/uclahs-cds/BL_Python/main/docs/processes/create_new_release.svg)

Existing packages can be found on @aholmes's [PyPI profile](https://pypi.org/user/aholmes/); the packages are prefixed with `BL-Python`. Once a package is published, you will find the new version in whichever project was published.

Please contact [@aholmes](https://github.com/aholmes) with any access issues or requests to the PyPI packages.