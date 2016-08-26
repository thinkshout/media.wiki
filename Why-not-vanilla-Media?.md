This page will discuss the current state of the [Media project](https://github.com/drupal-media/media) and why it is a better fit for us at this time. We'll also go into some of the features of Media that we might not want to use out of the box, that I've hamstrung in [our version](https://github.com/thinkshout/media) of the module.

## What Media is
In short, it's a module designed to collect all sorts of related media modules into one uber module. In its current implementation, it requires a lot of submodules. See:

https://drupal-media.gitbooks.io/drupal8-guide/content/

## How it works
Media's media management system is much more familiar if you've used Media in D7. Here I'll focus on the WYSIWYG button.

![Shows image of media button in WYSIWYG toolbar](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-button.png)

When you click the star button, the Media dialog box opens

![Shows the Media Library modal](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-library.png)

There are five tabs in this box -- a difference from the Lightning distro: All media, My media, Add Images, Add video, and Add document. I'll go into further details about a few of these sections below.

**All media/My media**:

![Shows the Media Library modal](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-library.png)

The Library search form is more complex, allowing the user to apply a published status and a sort. Selecting an image changes the style slightly, giving the desired item a green border and a checkbox overlay.

![Shows the Media Library modal with an image selected](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-library-selected.png)

Also note that unlike Lightning, the Media module gives you a tab for only items you've uploaded, which can be a nice feature and security option. This could, of course, be added to Lightning.

**Add Images**

![Shows the Add images modal on initial load](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-default-file-upload.png)

Note that this entire area is somewhat deceptive -- not only does it say you can Add image**s**, the File upload's help text is "Drag and drop **files** here to upload". That all seems to be telling me that this tab accepts multiple files, but when you attempt to add multiple files, you get an error that only one file is allowed.

For the Thinkshout version of the module, this drag-and-drop behavior is disabled, as explained in the "What's stripped here" section below. We replace this tab with an "Add image" tab, which shows the entity form that matches what you see when you add an image manually through /media/add/image.

**Add Document**

![Shows the Add document modal on initial load](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-default-document.png)

On this tab you see the Document Media entity form which matches what you would see if you added the entity manually through /media/add/document:

**Add video**

![Shows the Add video modal on initial load](https://raw.githubusercontent.com/wiki/thinkshout/media/images/media-default-video.png)

On this tab you see the Video Media entity form which matches what you would see if you added the entity manually through /media/add/video

**What happens when you select your media**

When you select your media for Lightning, you have the option to choose which view mode to display. This is standard Entity Browser behavior:

![Shows form to alter your media based on view mode](https://raw.githubusercontent.com/wiki/thinkshout/media/images/embed-media-as-thumbnail.png)

## What Media does well:
**Exposes you to what's available**
The Media module's approach is "Give them the lot and let them disable what they don't want." This means you will find out about helpful Media modules, like Image Crop, and Gallery entities that can be displayed using Slick Carousel. 

**Just a module**
The Media module is just that -- a module with a bunch of dependencies, but a module nonetheless. It doesn't get in the way of our own profiles.

**Crop available out of the box**
The Media module gives you the option of cropping your images out of the box. This is obviously of varying usefulness depending on the client and situation, and this behavior could use some deeper though, but it does work. See https://drupal-media.gitbooks.io/drupal8-guide/content/modules/crop/intro.html for more info.

## What Media does that isn't great for Thinkshout:
**Additional, unneeded behavior**
Just as Media lets you know about all this cool behavior, it also assumes you'll want all of it. You need to go through and delete unwanted view modes, bundles, and features if you think the client will not use them correctly, or if they're too buggy.

**Composer.json file needs work**
You can't use composer to get the media module right now. I have a PR in for this:

https://github.com/drupal-media/media/pull/22

**Less mature repo**
Compared to Lightning, which has a build up on D.O. That being said, this is being handled by what looks like the official Drupal Media team, so it likely has promise.

**You can't add Tweets and Instagram items from the WYSIWYG**
Unlike Lightning, which combines all external sources into one textarea, the Media module wants a tab for each media entity. This isn't available out of the box, but it would be simple enough to add tabs for each in the future. And you can still choose existing external media in the media library. You just can't add it there.

## What's stripped here
**Galleries/Slideshows**
These are cool, but require a lot of submodules to make work, and would likely need to be themed for each client. In this version, I've removed the entire concept of the Gallery.

**Drag and drop**
The original module is using dropzone.js to turn the uploads form on the WYSIWYG button into a drag and drop zone. However, this is confusing, because I can only select one file at a time there. My first instinct was to drop 4 files from my desktop onto the dropzone. This causes an error.

Eventually the [dropzonejs](https://www.drupal.org/project/dropzonejs) module is planning to add a multi-file field. When that happens, it will become much more useful, although the basic functionality is the same with current file upload fields -- you'll just get a bigger target box.

It's also possible that this behavior is intended to be used for slideshow/gallery content in a way I couldn't discover.