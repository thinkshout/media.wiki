This page will discuss the current state of the [Lightning project](https://www.drupal.org/project/lightning), particularly its handling of media, and why it isn't the best fit for us at this time.

## What Lightning is
In short, it's a distrobution designed to make site builders' lives easier with pre-built, robust media, layout, and workflow modules. 

This video is relatively recent about what Lightning is and what it does, and the whole thing is useful to know, but the Media section is relevant here:

https://youtu.be/NOYnMGlylvI?t=1153 (that should start you at the 19:00 minute mark)

## How it works
Lightning's media management system is straightforward. Here I'll focus on the WYSIWYG button.

![Shows the Lightning star WYSIWYG button](https://raw.githubusercontent.com/wiki/thinkshout/media/images/lightning-button.png)

When you click the star button, the Media dialog box opens

![Shows the Lightning media library modal](https://raw.githubusercontent.com/wiki/thinkshout/media/images/lightning-library.png)

There are only three tabs in this box -- a difference from the media module: Library, Upload, and Create Embed. I'll go into further details about each section below.

**Library**:

![Shows the Lightning media library modal](https://raw.githubusercontent.com/wiki/thinkshout/media/images/lightning-library.png)

The Library search form is simple, using just keywords and entity types. Selecting an image changes the style slightly, giving the desired item a green glow

![Shows the Lightning media library modal with an image selected](https://raw.githubusercontent.com/wiki/thinkshout/media/images/lightning-library-selected.png)

**Upload**

![Shows initial view for the Upload tab modal](https://raw.githubusercontent.com/wiki/thinkshout/media/images/upload-file-initial-lightning.png)

The Upload section is also very simple: Just an upload box. You can click the "Choose File" button OR drag and drop a file onto this input to add one.

You are then given the chance to save your uploaded file as an entity. Note: Lightning is using some intelligence here to determine whether this uploaded item should be saved as an Image or Document entity. This varies from the Media module.

Then, based on the document you uploaded, you see the correct Media entity form (image or document) which matches what you would see if you added the entity manually through /media/add/image or /media/add/document:

![Shows the Upload tab modal after you've uploaded a file](https://raw.githubusercontent.com/wiki/thinkshout/media/images/uploaded-file-lightning.png)

**Create Embed**

![Shows initial view for the Create Embed tab modal](https://raw.githubusercontent.com/wiki/thinkshout/media/images/create-embed-form.png)

The Create Embed box is also very simple: Just a textarea that can accept any kind of video or oembed-able url. Like the Uploads section, the Embed section parses your values and creates the correct type of Media entity automatically. There's no need to say "This is a tweet" or "This is a video" -- the same tab understands that.

**What happens when you select your media**

When you select your media for Lightning, you have the option to choose which view mode to display. This is standard Entity Browser behavior:

![Shows form to alter your media based on view mode](https://raw.githubusercontent.com/wiki/thinkshout/media/images/embed-media-as-thumbnail.png)

## What Lightning does well:
**Simple Media Browser experience**
The significant thing Lightning gives the user is simplicity. They have nicely reduced and streamlined upload and embed forms as mentioned above. They also don't enable a lot of additional behavior (no slideshow, no cropping, no drag and drop, no multi-image) to reduce confusion for new site builders. They keep things simple and let you decide what additional features you want.

**Stability**
Lightning is also actively maintained with detailed roadmaps. Releases come frequently, and it also has a suite of Behat tests all ready to go (although many of these are not related to the Media section).

## What Lightning does that isn't great for Thinkshout:
**Additional, unneeded behavior**
Although you "can" run Lightning for just its media or just its layout or just its workflow portions, it's not recommended. Attempting to do so will likely lead to bugs that might be given a lower fix priority.

**It's a distribution**
This means it's a profile, and we can only have one profile per project. Since we also use our own profile to build sites, we can't use both. The video talks about that at the end as well with some potential solutions, but they're not slam-dunks:

https://youtu.be/NOYnMGlylvI?t=2677 (starting at ~44:30)

**Not easy bulk uploads**
The nature of the Uploads form is such that one file means one entity, but media entities can have multiple associated files. It's an edge case, but it's on that isn't handled out of the box for Lightning.
