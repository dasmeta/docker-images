# Why
Basic php-fpm image that can be used along nginx.

Has composer and opcache configured by default with minimum values that is suitable for small application for dev envs.

## Breaking change in `0.2.0-8.4`

Git, OpenSSH, compilers, and development headers move to
`dasmeta/php-fpm:0.2.0-8.4-build`. Use that tag for Composer source installs,
PECL installs, and PHP extension compilation. Copy the built application and
dependencies into the final image based on `dasmeta/php-fpm:0.2.0-8.4`. When
compiling an additional PHP extension, include its runtime libraries and
configuration in the final image along with the compiled module.

## Notes
Consider adjusting opcache.memory_consumption to be 20-30% of total memory assigned to the container.
