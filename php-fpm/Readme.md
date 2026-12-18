# Why
Basic php-fpm image that can be used along nginx.

Has composer and opcache configured by default with minimum values that is suitable for small application for dev envs.

## Use the build and runtime images

Use the `-build` tag for Composer installs that need Git or SSH and for PHP
extension compilation. Use the matching runtime tag for the final application
image and copy the built application and dependencies into it. When compiling an
additional PHP extension, include its runtime libraries and configuration in
the final image along with the compiled module.

## Notes
Consider adjusting opcache.memory_consumption to be 20-30% of total memory assigned to the container.
