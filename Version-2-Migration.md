# Migrate From Version 1 to Version 2

The majority of projects will not require any formal migration as much of the original structure is intact. The cases where migration is required are listed below.

## Authorization

The authorization system has been refactored entirely to use [WP Native Auth](https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/). If you need to use native author prior to version 5.6 of WP, you may use the [plugin](https://github.com/wordpress/application-passwords) 

The original system will not work at all, so either stay on version 1 or convert accordingly. 

