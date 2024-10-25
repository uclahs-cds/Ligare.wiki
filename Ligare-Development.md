`Ligare` is a mono-repo containing several independent libraries, which are noted under [Available Libraries](https://github.com/uclahs-cds/Ligare/blob/c37ea4108f6d155046c620d98235a5e0461bc1ac/README.md#available-libraries).

Follow this guide to learn how to contribute to `Ligare`'s development.

# Local Configuration

When developing from within the mono-repo, the libraries can be individually installed via their path under `src/`. Both the mono-repo and each library have their own set of dependencies.

Because some `Ligare` libraries depend on other `Ligare` libraries, individual `pyproject.toml` files may need adjustment in your local development environment so that the libraries are not installed from PyPI, but are instead referenced through your development environment. For example, `Ligare.all`'s [`pyproject.toml`](https://github.com/uclahs-cds/Ligare/blob/160f7d4864eab68fdd99b31c6ee39b71f5866ff0/pyproject.toml#L30-L39) contains the following `dependencies`:

```toml
dependencies = [
    "Ligare.AWS",
    "Ligare.database",
    "Ligare.development",
    "Ligare.GitHub",
    "Ligare.platform",
    "Ligare.programming",
    "Ligare.testing",
    "Ligare.web"
]
```

If we were to install this library directly, `pip` would pull all of these dependencies from PyPI. Because we might be developing code across these libraries, we don't want this. The fix is to use `pip`'s [local project install](https://pip.pypa.io/en/stable/topics/local-project-installs/) functionality, and adjust `dependencies` as follows, replacing `some/dir` with the actual path:

```toml
dependencies = [
    "Ligare.AWS @ file:///some/dir/Ligare/src/AWS",
    "Ligare.database @ file:///some/dir/Ligare/src/database",
    "Ligare.development @ file:///some/dir/Ligare/src/development",
    "Ligare.GitHub @ file:///some/dir/Ligare/src/GitHub",
    "Ligare.platform @ file:///some/dir/Ligare/src/platform",
    "Ligare.programming @ file:///some/dir/Ligare/src/programming",
    "Ligare.testing @ file:///hsome/dir/Ligare/src/testing",
    "Ligare.web @ file:///some/dir/Ligare/src/web"
]
```

# Utilize the Libraries

It is highly recommended to use [editable installs](https://setuptools.pypa.io/en/latest/userguide/development_mode.html) during development. To do so, install the base dependencies with `pip install -e .` from the mono-repo root. Development dependencies can be installed with `pip install -e .[dev-dependencies]`. For convenience, you can run `./install_all.sh -e`.

# Things to be Aware of

Even when installing `Ligare.all` as an editable install, it turns out that the dependencies will be installed normally, rather than as editable installs. This means that, for example, if you make a change to `Ligare.web` under `src/web/`, that change will not be reflected unless the `src/web/` package is reinstalled. To avoid this, install the library dependencies individually. For example, `Ligare.web` would be installed as an editable install with `pip install -e src/web`.

Occasionally it seems `pip` may still end up installing the `Ligare` packages normally. When this happens, it can be resolved by removing the library directory that the dependency was installed into, then installing that dependency with `pip install -e src/...`
