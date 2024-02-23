`BL_Python` is a mono-repo containing several independent libraries, which are noted under [Available Libraries](https://github.com/uclahs-cds/BL_Python/blob/c37ea4108f6d155046c620d98235a5e0461bc1ac/README.md#available-libraries).

Follow this guide to learn how to contribute to `BL_Python`'s development.

# Local Configuration

When developing from within the mono-repo, the libraries can be individually installed via their path under `src/`. Both the mono-repo and each library have their own set of dependencies.

Because some `BL_Python` libraries depend on other `BL_Python` libraries, individual `pyproject.toml` files may need adjustment in your local development environment so that the libraries are not installed from PyPI, but are instead referenced through your development environment. For example, `BL_Python.all`'s [`pyproject.toml`](https://github.com/uclahs-cds/BL_Python/blob/160f7d4864eab68fdd99b31c6ee39b71f5866ff0/pyproject.toml#L30-L39) contains the following `dependencies`:

```toml
dependencies = [
    "BL_Python.AWS",
    "BL_Python.database",
    "BL_Python.development",
    "BL_Python.GitHub",
    "BL_Python.platform",
    "BL_Python.programming",
    "BL_Python.testing",
    "BL_Python.web"
]
```

If we were to install this library directly, `pip` would pull all of these dependencies from PyPI. Because we might be developing code across these libraries, we don't want this. The fix is to use `pip`'s [local project install](https://pip.pypa.io/en/stable/topics/local-project-installs/) functionality, and adjust `dependencies` as follows, replacing `some/dir` with the actual path:

```toml
dependencies = [
    "BL_Python.AWS @ file:///some/dir/BL_Python/src/AWS",
    "BL_Python.database @ file:///some/dir/BL_Python/src/database",
    "BL_Python.development @ file:///some/dir/BL_Python/src/development",
    "BL_Python.GitHub @ file:///some/dir/BL_Python/src/GitHub",
    "BL_Python.platform @ file:///some/dir/BL_Python/src/platform",
    "BL_Python.programming @ file:///some/dir/BL_Python/src/programming",
    "BL_Python.testing @ file:///hsome/dir/BL_Python/src/testing",
    "BL_Python.web @ file:///some/dir/BL_Python/src/web"
]
```

# Utilize the Libraries

It is highly recommended to use [editable installs](https://setuptools.pypa.io/en/latest/userguide/development_mode.html) during development. To do so, install the base dependencies with `pip install -e .` from the mono-repo root. Development dependencies can be installed with `pip install -e .[dev-dependencies]`. For convenience, you can run `./install_all.sh -e`.

# Things to be Aware of

Even when installing `BL_Python.all` as an editable install, it turns out that the dependencies will be installed normally, rather than as editable installs. This means that, for example, if you make a change to `BL_Python.web` under `src/web/`, that change will not be reflected unless the `src/web/` package is reinstalled. To avoid this, install the library dependencies individually. For example, `BL_Python.web` would be installed as an editable install with `pip install -e src/web`.

Occasionally it seems `pip` may still end up installing the `BL_Python` packages normally. When this happens, it can be resolved by removing the library directory that the dependency was installed into, then installing that dependency with `pip install -e src/...`