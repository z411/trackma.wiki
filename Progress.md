# Progress
The objective is to support all the features in every site, but development is still experimental so it's currently like this:

                              API support                        Interface Support
    ------------------------------------------------------  ----------------------------
    |            | MAL | Melative | VNDB | HB  | anilist |  | CLI | curses | GTK | QT  |
    ------------------------------------------------------  ----------------------------
    | Log-in     | Yes | Yes      | Yes  | Yes | *       |  | Yes | Yes    | Yes | Yes |
    | Fetch list | Yes | Yes      | Yes  | Yes | *       |  | Yes | Yes    | Yes | Yes |
    | Update     | Yes | No       | Yes  | Yes | *       |  | Yes | Yes    | Yes | P   |
    | Status     | Yes | No       | Yes  | Yes | *       |  | Yes | Yes    | Yes | P   |
    | Search/Add | Yes | No       | Yes  | *   | *       |  | Yes | Yes    | Yes | P   |
    | Delete     | Yes | No       | Yes  | Yes | *       |  | Yes | Yes    | Yes | P   |
    | View info  | No  | No       | Yes  | Yes | *       |  | Yes | Yes    | Yes | P   |
    ------------------------------------------------------  ----------------------------
P = Planned    
* = Not supported by the upstream API

The engine currently supports launching a media player and checking for already running players.

# Supported mediatypes
The objective is to support every mediatype in each site, but for now this is what we have:

* MAL: Anime, Manga
* HB: Anime
* Melative: Anime, Manga, VNs, LNs
* VNDB: VNs