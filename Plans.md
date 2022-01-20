Various aims and to-do's - if anyone else wants to fix something here, open an issue or something like that to let me know, otherwise I'll be trying to sort them out when I can. Some are probably quite easy, others might take a long while.
 
Pakku only looks at the first instance of IgnorePkg in /etc/pacman.conf, you should be able to have multiple IgnorePkg lines.

make command fails to build pakku, although it builds fine using the PKGBUILD - there's a recent bug on kitsunyan's repo about this and it was mentioned on the AUR comments.

Fix aur comments - Pakku says it is downloading these, but then doesn't. Something in the web-scraping has become outdated due to changes in the AUR I think.

After these are fixed - providing nothing else has failed due to updates elsewhere - Pakku should be returned to fully functional operation and it would be nice to make a stable release which would be worthy of the title once again, for "pakku" in the AUR, rather than just having "pakku-git" working

Further goals:

Sometimes after a build fails you need to delete the old build dir (default: /tmp/pakku-$USER) manually before you can rebuild again.

doas support - never used this myself but other aur helpers support it so it must be popular!

Language support: nim is not fully supported by gettext so it may need some manual intervention to extract the translatable strings:
https://forum.nim-lang.org/t/8191
There is already some groundwork for translations put in place by kitsunyan, the tr tags for example. I got this to work in my consolelogga app but that was C and built with scons which made it easier - it wasn't that difficult though. 

Anti-virus scanning - I think it would be possible to allow configurable antivirus scan commands to be run at PKGBUILD d/l, source d/l, built code and finished package stages. Some users are wary of the AUR and it would also make it that much harder for malware to exist in there. Automating this could be helpful for people with higher security requirements.