# Releases

The Roboquest software is released as three components:
* updater.py Python script
* rq_core docker image
* rq_ui docker image
When a version of any of these components is released, a few things must be updated.

## OS microSD image

- /opt/roboquest/version

## Releasing updater.py

- Define a git Label in the u## or u### format, assign it to Issues and PRs
- Update the VERSION constant in updater.py
- Add the Label as a git tag to the commit ID being released
- Update updater_version.txt on the registry

## Releasing rq_core

- Define a git Label in the v## format for a feature release or v##.# for a bug-fix release, assign it to Issues and PRs
- Update the VERSION constant in rq_manage.py and the version label in Dockerfile.roboquest_core
- Add the Label as a git tag to the commit ID being released
- Update image_versions.json on the registry

# Versioning

The most important version definition for the Roboquest application is embedded in the docker image as the "version" label.
There are also VERSION constants in a few of the source files.

## registry

* /var/www/html/image_versions.json
* /var/www/html/updater_version.txt:
* /var/www/html/firmware_version.txt:

## rq_core

* Dockerfile.roboquest_core: LABEL version
* scripts/updater.py: VERSION
* scripts/update_cli.bash: VERSION
* roboquest_core/rq_hat.py: VERSION                                            
* roboquest_core/rq_manage.py: VERSION
* roboquest_core/servo_tester.py: VERSION

## rq_ui

* src/params.js:RQ_PARAMS.VERSION
* src/params.js:RQ_PARAMS.CONFIG_FORMAT_VERSION
* public/js/rq_params.js:RQ_PARAMS.VERSION = '35.1'
* public/js/rq_params.js:RQ_PARAMS.CONFIG_FORMAT_VERSION
* public/js/rq_params.js:RQ_PARAMS.UPDATE_FORMAT_VERSION

Retrieve the image version using
```
docker inspect -f {{.Config.Labels}} registry.q4excellence.com:5678/rq_ui
```

## Other wikis
* [Roboquest releasing and versioning](https://github.com/billmania/roboquest/wiki/roboquest-wiki)

    Intended for building and releasing the Roboquest software.

* [rq_core user guides and troubleshooting](https://github.com/billmania/roboquest_core/wiki/rq_core-wiki)

    The core functionality running on the Raspberry Pi. Troubleshooting procedures for the core functionality.

* [rq_ui user guides](https://github.com/billmania/roboquest_ui/wiki/rq_ui-wiki)

    User guides for the browser User Interface components.

* [rq_addons](https://github.com/billmania/roboquest_addons/wiki/rq_addons-wiki)

    How to add student-written components to the Roboquest software.

