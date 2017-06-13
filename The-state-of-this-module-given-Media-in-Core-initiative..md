With the resolution of this issue https://www.drupal.org/node/2831274 we have entered a limbo zone where it's not a great idea to continue to use the Media module (as it's existed up until now) but it's also not yet time to hop onto the Media module that will come with core.

## Why can't we use the old Media module anymore?
* It's abandoned https://www.drupal.org/project/media
* It uses the media_entity module which will be replaced by the Core media 
* The "media" namespace will be used by Drupal as of 8.4. So running `drush en media` (for example) would never enable the media module.

## Why shouldn't we switch to Lightning?
* Continues to be more than we really need just for media management.
* It also uses media_entity

## Should we use the Media Entity module then?
* With 8.4 the media module will be "Experimental", meaning it will provide no upgrade path, and will likely not be at feature parity with the current version of the TS Media module. Feature parity here is:

- Entity Browser integration
- Video embeds
- Crop

* The media_entity module has promised to provide an upgrade path once Media-in-core is stable, although some of the supporting entity types might not be immediately available. See: https://www.drupal.org/node/2877211

Lightning's approach when D8.2 pulled Content Moderation into core was to continue to use the Workbench Moderation module until the Content Moderation module is no longer "Experimental". This saved them a lot of headaches when the Content Moderation module drastically changed in 8.3. Given there's nothing forcing us to use the core Media module until it's stable, and given the lack of glaring issues with the existing Media-not-in-core implementation, we're choosing to continue to maintain this "collection of useful modules" until Media-in-core is stable as well.

## What about the other modules that require media_entity?

Other than the entity_embed module, which is central to both our distribution and Lightning, the other Media modules are relatively lightweight, and I feel they could be altered to support the new version of the Media-in-core entity relatively quickly, if the time comes to that. The major exception is the Entity Embed module, which lists media_entity as a requirement. However, a brief scan of the code didn't show any real reason WHY media is required, other than a few configuration settings. In fact, you can successfully embed many type of entities using Entity Embed (we've specifically done blocks).

Given that, Entity Embed should also be a quick upgrade, when the time comes.