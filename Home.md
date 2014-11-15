Looking for more documentation? Try the [User Guide](http://navhaxs.au.eu.org/minecraft-dashboard/support.html)

### Priority
* Accommodate for the new json format for storing player lists; maintain legacy support

### Ideas
* easy copy WAN IP to clipboard
* easy show filename of jar being downloaded
* Mojang want eula.txt filled in - wrap into ui
* plugins
** bukget api (thru JSONAPI)
* allow connecting to remote servers thru JSONAPI
* update notifs
* multiple instances will have different window titles

### Somewhere over the rainbow
* rewrite in C#

### Implemented user feature requests
* download post 1.7 MC servers (thru JSONAPI)
* (simple) task scheduler function

### Squashed bugs and misc new features
* Don't crash if whitelist.txt has not been created yet
* Handling HTTP Error 451: bukkit DCMA
* Store task scheduler settings in local jsn file (http://stackoverflow.com/questions/8688724/how-to-store-a-list-of-objects-in-application-settings) for making multiple instances possible later on