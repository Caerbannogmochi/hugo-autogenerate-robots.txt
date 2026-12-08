# hugo-autogenerate-robots.txt
A quite messy method of autogenerating a robots.txt file, for use with Hugo websites

# Preliminary Notes
This program expects you to assign a custom variable called "permission" to the bulk of your pages. This is because I built it to work with my automatic CC copyright tool, and so the variable was already there. Thus, the code expects you to have a fully capitalized name for one of the creative commons licenses there; if that isn't present it won't do much. There is also a "restricted" classification, for pages you don't want to leave your website. This repository includes a banner you can use if you wish, although you will need to put a reference to it in your layouts.

In use, it may look like:

+++  
date = 2026-11-09  
title = 'Fucked Up Cryptids, Here We Come - Outlooks - An alternative to Pulp Archetypes'  
description = "An alternative group of archetypes, meant to work with non-pulp adventures and the other FUC rules."  
*permission = "BY"*  
toc = true  
+++  

This code has a tough time with bulk bans, like the one I established for the AI crawlers -- if you use this and find a way to get just the slash while maintaining page-by-page bans, let me know. Otherwise, that's why I fling all the no permission bits right in front of the actual bans. Additionally, although there is supposed to be a time-based date lock (to give humans a head start for reading some articles), I have no clue if it actually works.

# Things that would be cool at some point, but IDK how I'd actually do them:
- Find a way to automatically update the various lists of crawlers
- Have the final robots.txt file not contain extraneous information (I.G, anything other than the / for bulk bans)
- Have a toggle for the debug info.
