# hugo-autogenerate-robots.txt
A quite messy method of autogenerating a robots.txt file, for use with Hugo websites

# Preliminary Notes
This program expects you to assign a custom variable called "permission" to the bulk of your pages. This is because I built it to work with my automatic CC copyright tool, and so the variable was already there. Thus, the code expects you to have a fully capitalized name for one of the creative commons licenses there; if that isn't present it won't do much.

In use, it may look like:

+++
date = 2026-11-09
title = 'Fucked Up Cryptids, Here We Come - Outlooks - An alternative to Pulp Archetypes'
description = "An alternative group of archetypes, meant to work with non-pulp adventures and the other FUC rules."
*permission = "BY"*
toc = true
+++

