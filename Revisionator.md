## What is the Revisionator?

The Revisionator will keep you patched up! I was talking with someone on Discord who was adding new styling to their EMCO tabs in a package they were working on. And it was difficult because they weren't showing up. This was primarily due to their usage of EMCO:save and EMCO:load which were overwriting any changes he made to the default setup with the previously saved settings. Ordinarily this is a good thing, because you want your user's customizations to be saved and override the defaults. But what if you are adding things and you want your users to gain the benefit of the new thing without them having to redo all their customizations?

The answer is one time patches. The Revisionator's entire purpose is to keep track of the current patch level applied, and when told to migrate will apply any patches added since the currently applied patch.

## Ok, I'm intrigued. How do I use it?

[API Docs](https://demonnic.github.io/mdk/current/classes/revisionator.html) \
[[Revisionator: Examples]]
