MaterialReader
==============

An unofficial, open source Android client for Reddit — a modernised fork of
upstream RedReader, now shipping as MaterialReader (`com.stormtroopercs.materialreader`).

![CI](https://github.com/stormtroopercs/RedReader/actions/workflows/build.yml/badge.svg?branch=main)
[![GitHub release](https://img.shields.io/github/v/release/stormtroopercs/RedReader?include_prereleases)](https://github.com/stormtroopercs/RedReader/releases)

Features
--------

* Free and open source, with no ads or tracking
* Lightweight and fast
* Swipe posts left and right to perform customizable actions, such as
    upvote/downvote, or save/hide
* Advanced cache management - automatically stores past versions of posts and
    comments
* Support for multiple accounts
* Two-column tablet mode (can be used on your phone, if it’s big enough)
* Image and comment precaching (optional: always, never, or Wi-Fi only)
* Built-in image viewer, and GIF/video player
* Multiple themes, including night mode, and ultra black for AMOLED displays
* Support for Android 5.0+
* Translations for multiple languages
* Accessibility features and optimization for screen reader use


Downloading
-----------

MaterialReader APKs are published on GitHub Releases (per-ABI split APKs):

https://github.com/stormtroopercs/RedReader/releases

The original upstream RedReader remains available on Google Play and F-Droid
(`org.quantumbadger.redreader`); this fork ships as `com.stormtroopercs.materialreader`
and is not listed in those stores.


Translating
-----------

Please help translate RedReader into new languages, or improve the
translations for existing languages! Translations are maintained in the
upstream Weblate project and merged into this fork:

https://hosted.weblate.org/projects/redreader/strings/

[![Translation status](https://hosted.weblate.org/widgets/redreader/-/287x66-grey.png)](https://hosted.weblate.org/engage/redreader/?utm_source=widget)


Pull Requests
-------------

Please see the contribution guidelines in
 [CONTRIBUTING.md](CONTRIBUTING.md). 


Building
--------

MaterialReader is built using Gradle. On Linux, simply run:

    ./gradlew installDebug


License
-------

RedReader is licensed under the GPL, version 3. A copy of the license is
included in [LICENSE.txt](LICENSE.txt).


Thanks
------

A full list of contributors is included in the [changelog](src/main/assets/changelog.txt).
