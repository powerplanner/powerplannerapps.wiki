Here's some tips for faster build times...

# Disable Search Indexer for project

The Windows Search indexer might be indexing your project, which is unnecessary. Exclude the entire project.


# Re-install Windows

If you're experiencing deploy times of 3-4 minutes like I was, completely wiping my PC and re-installing Windows and everything else dramatically changed things (went down to 55 seconds).


# Remaining bottleneck

The last remaining bottleneck seems to be that the Dex Fast Deployment isn't utilized, in the build logs, it is set to false. Xamarin Docs claim this can happen on devices where ADB blocks access to `/data/data`, but I couldn't figure out how to fix that. Even a brand new Xamarin project, this ends up being false in the build logs, so I think it's just a limitation of my device.


# Things that didn't work

* Enabling aapt2
  * It didn't seem to deploy any faster
* Scoping the <AndroidSupportedAbis> to just the device one (arm64-v8a)
  * No time difference
* <AndroidExplicitCache>True</AndroidExplicitCache>
  * No time difference
* Changing csproj booleans from `True` to `true` (since that's what it seems to prefer)
  * No time difference
* Removing the MultiDex from the AppManfiest
  * No difference


# Things I did in the project to increase build speeds

* Set Linking to None
  * Even though I read somewhere that Sdk linking is faster, None seems to be faster (and is what a new Xamarin project defaults to)
* Enabled aapt2 (maybe it is marginally faster? It's default for new Xamarin projects)