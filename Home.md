Looking for more documentation? Try the [User Guide](http://navhaxs.au.eu.org/minecraft-dashboard/support.html)

### Ideas
* easy show filename of jar being downloaded
* Mojang want eula.txt filled in - popup in ui
* allow connecting to remote servers thru JSONAPI (stage 1: console only)
* enable dashboard to remote manage other dashboard instances
* multiple instances will have different window titles
* update notifs
* plugins


** bukget api (thru JSONAPI)

### Somewhere over the rainbow
* rewrite in C#

### Implemented user feature requests
* Accommodate for the new json format for storing player lists; maintain legacy support (whitelist.txt etc)
* download post 1.7 MC servers (uses JSONAPI to get download string)
* (simple) task scheduler function

### Squashed bugs and misc new features
* Don't crash if whitelist.txt has not been created yet
* Store task scheduler settings in local jsn file (http://stackoverflow.com/questions/8688724/how-to-store-a-list-of-objects-in-application-settings) for making multiple instances possible later on
* easy copy WAN IP to clipboard
* Handling HTTP Error 451: bukkit DCMA
* added registry search string for JRE 1.8