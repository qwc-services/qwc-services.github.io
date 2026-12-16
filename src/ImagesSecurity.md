Docker Images & Security
========================

The following table outlines the available tags of Docker images of QWC services, as well as the update policy of the Python dependencies:

| Tag               | Description                                                 | Python dependencies      |
|-------------------|-------------------------------------------------------------|--------------------------|
| `vYYYY.MM.DD`     | Manually tagged master/main branch builds.                  | According to `uv.lock`.  |
| `latest`          | Automatic weekly builds (Thursdays) of master/main branch.  | Latest compatible with `pyproject.toml`, `uv.lock` ignored. |
| `vYYYY.z-lts`     | Manually tagged LTS branch builds.                          | According to `uv.lock`.  |
| `latest-YYYY-lts` | Automatic weekly builds (Thursdays) of LTS branch.          | Latest compatible with `pyproject.toml`, `uv.lock` ignored. |

Specifically, the `latest` and `latest-lts` images use the latest available Python dependencies which are compatible with the version constraints declared in `pyproject.toml`, ignoring the pinned versions in `uv.lock`. These images are built automatically and the dependency set is generally not human-tested.

On the other hand, the `vYYYY.MM.DD` and `vYYYY.z-lts` images respect the pinned Python dependency version in `uv.lock`, and this dependency set is generally human tested.

The [UWSGI base images](https://github.com/qwc-services/qwc-uwsgi-base/), which serves as a base image for most QWC services, are also rebuilt on weekly basis (each Wednesday), pulling in the latest OS packages of the OS version declared in the respective Dockerfiles of the `alpine` and `ubuntu` images.

Finally, the `qwc-qgis-server` image is also rebuilt on a weekly basis, each Thursday.

This means that, users are given the following possibilities regarding update policy:

* Use `latest` or `latest-lts` if you want to get the latest available dependencies as soon as possible.
* Use the manually tagged versions if you prefer to rely on a verified dependency set.

# Security reports

You can see the security status of the master, LTS and previous LTS images at [docs.qwc.app/qwc-security-scans](https://docs.qwc.app/qwc-security-scans).

