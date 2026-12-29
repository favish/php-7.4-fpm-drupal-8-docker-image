# PHP-7.4-FPM-Drupal-8-Docker-Image

### Notes

Includes php and several dependencies for Drupal and commonly used drupal modules:

- Redis Support
- GD
- Imagick (image derivatives for gifs with multiframe support)
- Storage backends: mysql and mongo
- multibyte strings (mbstring)
- opcache (speed improvement that avoids recompiling with every request)
- Blackfire probe for profiling (can be used on production with no performance penalty)
- Xdebug for step debugging (can be used on production with no performance penalty becuase of `trigger` mode). See [Xdebug](https://xdebug.org/docs/all_settings#start_with_request) for more information.

### Use

You should add some extra configuration via `.ini` or `.conf` files in `/usr/local/etc/php-fpm.d` for tuning opcache
and/or file upload limits.

### Environment Variables
You will need to set the `XDEBUG_REMOTE_HOST` environment variable to the IP or hostname of the machine you wish
to connect and run Xdebug with. This defaults to `host.docker.internal` which allows the host to connect
when running Docker for Mac.


### History

This repo was previously included in a [mono repo](https://github.com/favish/docker-images) and the last published
tag with that repo was `php-7.4-fpm_drupal-8_1.1.0`. New versions are still published to the same image
on [Dockerhub](https://hub.docker.com/r/favish/php-7.4-fpm-drupal-8). The first tag published with this repo is `2.0.0`.

### Publishing

GitHub Actions (`.github/workflows/publish.yml`) builds the image. Push a git tag with the new version, such as `3.0.6`,
to publish `favish/php-7.4-fpm-drupal-8:3.0.6` to Docker Hub. Pull requests and manual runs build and check the image
without publishing it.

Publishing needs the `DOCKERHUB_TOKEN` repository secret: a Docker Hub access token for the `favishdev` account with
Read & Write access.

### Release Notes
v3.0.5 - Simplify php extensions and remove need for standalone xdebug image
v2.1.0 - Updated docker image to use bullseye in order to update image certificates

