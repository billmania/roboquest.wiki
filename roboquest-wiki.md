**Roboquest wiki**

# Versioning

The most important version definition for the Roboquest application is embedded in the docker image as the "version" label.
There are also VERSION constants in a few of the source files.

## registry

* /var/www/html/firmware_version.txt:image_versions.json
* /var/www/html/firmware_version.txt:updater_version.txt:
* /var/www/html/firmware_version.txt:firmware_version.txt:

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


