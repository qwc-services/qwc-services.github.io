Schema validation changes
------------------------

As of the `v2026.12.06` mass image update, QWC Services now offer endpoints to validate service configurations via `/validate_config`.  The QWC ConfigGenerator will attempt to discover available config validation endpoints by scanning the network for all `qwc-service` network aliases. To this end, you can specify the `qwc-service` alias for each relevant container in your `docker-compose.yml`, i.e.:
```yml
  qwc-ogc-service:
    image: ...
    networks:
      default:
        aliases:
          - qwc-service
  ...
```
If you are using a custom docker network, change `default` with the name of your network.

The advantage of using the service validation endpoints, instead of the schemas bundled in the `qwc-config-generator` images, is that the schemas will always match the actually running QWC service (relevant i.e. if you mix lts images with master branch images), and the service validation endpoints will also honour the config values set as environment variables in the container environment.

The bundled schemas in `qwc-config-generator` remain available as a fallback.

QWC QGIS Server plugin changes
------------------------

As of `v2026.10.23`, QWC QGIS Server plugins are included in `qwc-qgis-server` Docker image itself, rather than having to be explicitly mounted from an external location as a volume.

Plugins stay disabled by default, and need to be explicitly enabled via the `ENABLED_PLUGINS` Env-Var, see the [`qwc-qgis-server` README](https://github.com/qwc-services/qwc-qgis-server#plugins).

Plugins can still be manually mounted as volumes, so existing setups should run without requiring any change. It is however recommended to switch to the embedded QWC QGIS Server plugins instead, as this will ensure plugin updates are automatically obtained when updating the `qwc-qgis-server` image.

Updating to qwc-ogc-service:v2026.10.23
------------------------

As of `qwc-ogc-service:v2026.10.23`, the `qwc-feature-info-service`, `qwc-legend-service` and `qwc-print-service` have been integrated into the `qwc-ogc-service` itself. When updating to `qwc-ogc-service:v2026.10.23`, please also update to `qwc-config-generator:v2026.10.23` and remove the now obsolete services from your setup, in particular:

- Drop the `qwc-feature-info-service`, `qwc-legend-service` and `qwc-print-service` containers from `docker-compose.yml` and also the rules in `api-gateway/nginx.conf`. Also, move the relevant volume mounts of these services to the `qwc-ogc-service`, i.e.:
```yml
  qwc-ogc-service:
    image: docker.io/sourcepole/qwc-ogc-service:v2026.10.23
    environment:
      ...
    volumes:
      - ./volumes/config:/srv/qwc_service/config:ro
      - ./pg_service.conf:/srv/pg_service.conf:ro
      - ./volumes/legends:/legends
      - ./volumes/info-templates:/info_templates:ro
```
- Adjust your `tenantConfig.json` by moving all the `featureInfo`, `legend` and `print` configurations into the `ogc` configuration. Most configuration variables will keep their name, but check the [schema definition](https://github.com/qwc-services/qwc-ogc-service/blob/master/schemas/qwc-ogc-service.json) to make sure. Note that the schema will not fail to validate configurations which contains unrecognized keys, so invalid settings will be easily caught.
- Finally, still in the `tenantConfig.json`, adjust the `feature_info` and `legend` URLs in the `ogc` service configuration under `generator_config -> wms_services -> online_resources`, as well as the `info_service_url`, `legend_service_url` and `print_service_url` URLs in the `mapViewer` service configuration under `config`, setting these to point to the OGC service (typically `/ows` or `/<tenant>/ows`).

v2026.08.22 mass image update
------------------------

`qwc-services-core` has been updated to `1.7.0` in all QWC service images, which will now internally use a distinct `JWT_SECRET_KEY` for each JWT `access_token_cookie` cookie path on multi-tenant setups. Consequently, users with multi-tenant setups will need to update all QWC services to `v2026.08.22` to ensure that the JWT tokens can be correctly decoded across services.

Updating to qwc-map-viewer:v2026.08.13
------------------------

In `qwc-map-viewer:v2026.08.13`, bookmarks were improved to support public bookmarks (i.e. bookmarks which will be visible for all users). To allow a user to publish a public bookmark, permit a `capability` Resource with name `public_bookmarks` in the QWC Admin Gui. This functionality will require also updating to `qwc-config-db-migrate:v2026.08.13`, `qwc-config-generator:v2026.08.13`, `qwc-admin-gui:v2026.08.13` and `qwc-permalink-service:v2026.08.13`.

QWC Base DB 17 and 18 postgres version mismatch before 07.08.2026
-----------------------------------------------------------------

The `qwc-base-db:17` and `qwc-base-db:18` images built before `07.08.2026` were incorrectly built from a Postgres 16 base image. If one of these images was used, please change to `qwc-base-db:16` and then, if desired, dump and restore the DB to upgrade to `qwc-base-db:17` or `qwc-base-db:18`.


Updating to qwc-map-viewer:v2026.06.09
------------------------

As of `qwc-map-viewer:v2026.06.09`, the limitation that 1:N relation child table foreign keys must refer to parent primary keys has been removed. When updating to `qwc-map-viewer:v2026.06.09`, you must also update to `qwc-config-generator:v2026.06.09` and `qwc-data-service:v2026.06.09`. Also, if you implemented a custom `EditingInterface`, note that the signature of `getRelations` has changed, and that the `qwc-data-service` has a new `/relations` endpoint for returning relation values.

Updating to qwc-map-viewer:v2026.02.24
------------------------

In `qwc-map-viewer:v2026.02.24`, the `tiles3d` and `objects3d` fields of a `map3d` configuration block have been replaced by a unified `objects` field, see [View3D](../topics/View3D.md). Consequently, also the `3D Tiles Tileset` resource type has been renamed to `3D Object`. Therefore, when updating to `qwc-map-viewer:v2026.02.24`, also update to `qwc-base-db-migrate:v2026.02.24`, `qwc-config-generator:v2026.02.24` and `qwc-admin-gui:v2026.02.24`.

Updating to qwc-map-viewer:v2026.02.01 \[2025-lts &rarr; 2026-lts\]
------------------------

As of `qwc-map-viewer:v2026.02.01`, the `editConfig` will not be embedded in the `themes.json` anymore, but will be dynamically loaded on-demand. This reduces the size of the initial `themes.json`. When updating to `qwc-map-viewer:v2026.02.01`, you will also need to update to `qwc-config-generator:v2026.01.30` and then run the config generator.

Updating to qwc-map-viewer:v2026.01.14 \[2025-lts &rarr; 2026-lts\]
------------------------

The Bookmarks plugin UI refresh in `qwc-map-viewer:v2026.01.14` also requires an update to `qwc-permalink-service:v2026.01.14`.

Updating to qwc-map-viewer:v2026.01.06 and qwc-config-generator:v2026.01.06 \[2025-lts &rarr; 2026-lts\]
------------------------

Due to some changes in how viewer asset and viewer task permissions are enforced, when updating to `qwc-map-viewer:v2026.01.06`, also the `qwc-config-generator` image should be updated to `v2026.01.06`.

Updating to qwc-map-viewer:v2025.11.12 \[2025-lts &rarr; 2026-lts\]
------------------------

`qwc-map-viewer:v2025.11.12` now supports reading editConfigs from imported layers if the service capabilities, returned by a `qwc-ogc-service`, report an `EditConfig` address. For this to work, also update to `qwc-config-generator:v2025.11.12` and `qwc-ogc-service:v2025.11.12` and ensure your `tenantConfig.json` contains an `edit_config` entry in the `ogc` service configuration as follows:
```
      "name": "ogc",
      "generator_config": {
        "wms_services": {
          "online_resources": {
            "service": "/ows/",
            "feature_info": "/api/v1/featureinfo/",
            "legend": "/api/v1/legend/",
            "edit_config": "/editConfig.json?map="
          }
        }
      },
      ...
```

Updating to qwc-admin-gui:v2025.11.05 \[2025-lts &rarr; 2026-lts\]
------------------------

The `qwc-admin-gui:v2025.11.05` uses the new possibilities to abort the config generator workers introduced in `qwc-config-generator:v2025.11.05`. When updating to `qwc-admin-gui:v2025.11.05`, also update to `qwc-config-generator:v2025.11.05`.

New WFS permission model, removal of `Data (read)` resource type \[2025-lts &rarr; 2026-lts\]
------------------------

As of

- `qwc-config-generator:v2025.08.05`
- `qwc-ogc-service:2025.09.01`
- `qwc-admin-gui:v2025.08.05`
- `qwc-base-db-migrate:v2025.08.05`

a new WFS permission model has been introduced, replacing the setting `generate_wfs_services` in `tenantConfig.json` with proper WFS resources. See [WFS Permissions](../configuration/ResourcesPermissions.md#wfs-permissions) for further information on the new WFS permission model.

Also note that the `Data (read)` resource type has been removed, as it is equivalent to `Data` without the `write` flag. Existing `Data (read)` resources will be automatically converted to `Data` by `qwc-base-db-migrate:v2025.08.05`.

Updating to qwc-config-generator:v2025.07.22 \[2025-lts &rarr; 2026-lts\]
------------------------

As of `qwc-config-generator:v2025.07.22`, attribute resources created in the `qwc-admin-gui` shall be named by the name of the attribute, not its alias.

Updating to qwc-admin-gui:v2025.04.23 and qwc-db-auth:v2025.04.23 \[2025-lts &rarr; 2026-lts\]
------------------------

`qwc-admin.gui:v2025.04.23` now supports setting a flag that the user password must be changed on the next login, and
and `qwc-db-auth:v2025.04.23` enforces this setting. As this requires a DB schema change, make sure you are also using
`qwc-base-db-migrate:v2025.04.23` or newer.

Updating to qwc-permalink-service-v2025.03.19 \[2025-lts &rarr; 2026-lts\]
------------------------

Due to a DB schema change required by `qwc-permalink-service-v2025.03.19`, make sure you are also using `qwc-base-db-migrate-v2025.03.19` or newer.

Updating to qwc-map-viewer-demo-v2025.03.06 \[2025-lts &rarr; 2026-lts\]
------------------------

The `qwc-map-viewer-demo` images have been replaced by the `qwc-map-viewer` images (without the `-demo` suffix). Reference this image instead in your `docker-compose.yml`:

```yml
   qwc-map-viewer:
-    image: docker.io/sourcepole/qwc-map-viewer-demo:<tag>
+    image: docker.io/sourcepole/qwc-map-viewer:<tag>
```

Updating to qwc-permalink-service-v2024.12.14 \[2024-lts &rarr; 2025-lts\]
------------------------

When updating to `qwc-permalink-service-v2024.12.14`, make sure to also update to `qwc-config-db-migrate-v2024.12.14` to update the schema of the `user_bookmarks` table. The bookmarks are now stored by user id instead of username.

qwc-services v2024.11.18 mass update update \[2024-lts &rarr; 2025-lts\]
------------------------

As a result of `PyJWT` 2.10.0 enforcing that the JWT `sub` claim values must be strings, `qwc-services-core` 1.3.34 was updated to store the qwc identity in a separate `qwc_identity` claim, and all QWC images were updated to use this version. Consequently, if you use any QWC Service image version v2024.11.18 or newer, you will also need to update any other QWC Service image to this or a newer version to ensure that correct that the JWTs are issued and read correctly by all services.

New qwc-document-service, jasper-reporting-service obsolete \[2024-lts &rarr; 2025-lts\]
------------------------

As of 2024.09.15, the `jasper-reporting-service` is obsolete, its functionality has been integrated into the `qwc-document-service`. Check out the new [Reports](../topics/Reports.md) chapter to learn more about integrating the reporting functionality into QWC.

Split categorized layers functionality rewritten as QGIS Server plugin \[2024-lts &rarr; 2025-lts\]
------------------------

As of 2024.02.02 the split categorized layers functionality previously part of `qwc-config-generator` has been rewritten as a [QGIS Server plugin](https://github.com/qwc-services/qwc-qgis-server-plugins/tree/main/split_categorized).

This greatly simplifies the handling of such projects. The `-noqgis` image tag suffix in `qwc-config-generator:vXXXX-noqgis` has been dropped resp. shipped as the regular `qwc-config-generator:vXXXX` docker images.

See the [categorized layers documentation](https://qwc-services.github.io/master/configuration/ThemesConfiguration/#split-categorized-layers) for instructions how to configure the new `split_categorized` plugin.

Updating to qwc-data-service v2024.05.21 \[2024-lts &rarr; 2025-lts\]
------------------------

The `qwc-data-service` version 2024.05.21 introduces two now logging fields `create_user_field` and `create_timestamp_field`. Record creation will now be logged to these fields, if set, and record updates will be logged to `edit_user_field` and `edit_timestamp_field`. Previously, both record creation and updates were logged to `edit_user_field` and `edit_timestamp_field`. As of v2024.05.21, you need to set `create_user_field` and `create_timestamp_field` (also to the same values as `edit_user_field` and `edit_timestamp_field`) if you want to log creation.

2023.10.24 qwc-base-db rework \[2023-lts &rarr; 2024-lts\]
------------------------

As of 2023.10.24 the QWC base DB image has been reworked as follows:

* Migrations were moved to the `qwc-base-db` repository, the `qwc-config-db` repository is now obsolete.
* A new `qwc-base-db-migrate` image helps migrating dockerized or external config DBs.
* Demo data will be initialized by an optional setup script in `qwc-docker`, the `qwc-demo-db` repository is now obsolete.

To use the new images, replace

```yml
  qwc-postgis:
    image: docker.io/sourcepole/qwc-demo-db:<version>
  ...
```

with

```yml
  qwc-postgis:
    image: sourcepole/qwc-base-db:<pg_version>
    environment:
      POSTGRES_PASSWORD: '' # TODO: Set your postgres password here!
    volumes:
     - ./volumes/db:/var/lib/postgresql/docker
     # If you don't want/need the demo data, you can remove this line
     - ./volumes/demo-data/setup-demo-data.sh:/docker-entrypoint-initdb.d/2_setup-demo-data.sh
    ports:
     - "127.0.0.1:5439:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s

  qwc-config-db-migrate:
    image: sourcepole/qwc-base-db-migrate:<version>
    volumes:
     - ./pg_service.conf:/tmp/pg_service.conf:ro
    depends_on:
     - qwc-postgis
```

in your `docker-compose.yml`.

Note:

- It is now mandatory to set your own `POSTGRES_PASSWORD`.
- You can keep your previous `volumes/db` postgres data folder, but it is recommended to make a backup.
* The `sourcepole/qwc-base-db` images are versioned according to the Postgres major version (i.e. 13, 14, 15, ...).
* The `sourcepole/qwc-base-db-migrate` images are versioned by date (`vYYYY.MM.DD`)
- See the [`qwc-base-db` README](https://github.com/qwc-services/qwc-base-db) for more information.
- As of `2023.10.24` the name of the database was changed to the more generic `qwc_services` instead of `qwc_demo`.

Upgrading to qwc service images v2022.01.26
------------------------

The `qwc-uwsgi-base` images have been changed to allow for configurable UID/GID of the `uwsgi` process. The default is `UID=33` and `GID=33`, you can override it by setting the `SERVICE_UID` and `SERVICE_GID` environment variables in `docker-compose.yml`.

As a consequence, `/var/www` is not necessarily anymore the home directory of the user wich runs `uwsgi`, and therefore the `qwc-uwsgi-base` images now set `ENV PGSERVICEFILE="/srv/pg_service.conf"`. You'll therefore need to adapt your `pg_service.conf` volume mounts in your `docker-compose.yml` to point to that location, i.e.

    [...]
    - ./pg_service.conf:/srv/pg_service.conf:ro
    [...]

Upgrading to qwc-config-generator-v2022.01.12
------------------------

- `scanned_projects_path_prefix` has been dropped as a config setting. Instead, `qgis_projects_scan_base_dir` must be a directory below `qgis_projects_base_dir`, and the prefix is automatically computed internally.
- `scanned_projects_path_prefix` has been added as a config setting as the output path for preprocessed qgis projects. It must be a directory below `qgis_projects_base_dir` to which the config service is allowed to write.

Upgrading from qwc service images v2021.x to v2022.01.08 or later
------------------------

Starting with v2022.01.08, the requirements of all services where updated to use Flask-JWT-Extended 4.3.1.

Flask-JWT-4.x changes the JWT format (see [4.0.0 Breaking Changes](https://flask-jwt-extended.readthedocs.io/en/stable/v4_upgrade_guide.html#encoded-jwt-changes-important)), which can result in QWC Services returning a `Missing claim: identity` error message.

To avoid this:
* Change your JWT secret key in `.env`.
* Ensure all services are upgraded to v2022.01.12 or later (if such a version exists). Please omit v2022.01.08 and v2022.01.11.
