Looking for user documentation? Try the [User Guide](http://navhaxs.au.eu.org/minecraft-dashboard/support.html)

## Development status
My current effort is rewriting this thing in C#, for a couple of *hopefully sensible* reasons:
- Provide a more accessible way to translate the application.
- Restructure code, and implement proper MVVM design patterns.

## Some notes for development

### I just downloaded the source, but it won't build!
Everything I push onto the public git repo should compile. If there are dependency errors, there probably is a problem with NuGet package restore. Open the Package Manager Console and run:

    Update-Package -Reinstall

Not sure if this is something I caused, or a bug with NuGet.

## New ideas for features
Every project has a bunch of crazy ideas that you just *wished* were implemented...
* easy show filename of jar being downloaded
* allow connecting to remote servers thru JSONAPI (stage 1: console only)
* enable dashboard to remote manage other dashboard instances
* multiple instances will have different window titles
* update notifs
* plugins


** bukget api (thru JSONAPI)

## Implemented user feature requests
✔ Accommodate for the new json format that Minecraft servers use for storing player lists; continue maintaining legacy support for the older style whitelist.txt etc. files.

✔ Download post 1.7 vanilla Minecraft server versions. Uses JSON to get the download urls direct from Mojang.

✔ (Simple) task scheduler function to automate server commands and backups.

✔ Mojang want eula.txt filled in - popup a helpful message to the user.

### Squashed bugs and misc new features
✔ Don't crash if whitelist.txt has not been created yet.

✔ Store task scheduler settings in local jsn file (http://stackoverflow.com/questions/8688724/how-to-store-a-list-of-objects-in-application-settings) for making multiple instances possible later on.

✔ Easily copy WAN IP to clipboard.

✔ Handling the unfortunate events of the Bukkit DCMA: HTTP Error 451 in the downloader screens

✔ Added registry search string for JRE 1.8