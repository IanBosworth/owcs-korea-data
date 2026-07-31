# OWCS Korea Hero Meta data

This repository publishes versioned, approved-only datasets behind
[makoslab.com](https://makoslab.com), an independent OWCS Korea hero-meta
tracker maintained by Nuclearmako.

## Get the data

Release downloads are published as immutable assets on the
[GitHub Releases page](https://github.com/IanBosworth/owcs-korea-data/releases).
Each release includes:

- aggregate hero statistics in CSV and JSON;
- normalized approved-only match, map, ban, segment, and Echo-copy data;
- a manifest describing the release boundary and record counts;
- `SHA256SUMS.txt` for file verification; and
- a data-license notice.

Files attached to an existing version are never replaced. Corrections are
published as a new release and linked to the affected version.

## Publication boundary

Only maps explicitly approved in the private review workspace are eligible for
publication. Release generation fails closed when an approved map is missing
required source, VOD, timestamp, side-mapping, patch, hero-ban, or map-type
coverage, or when it still has an open review item.

Public releases exclude the mutable working database, classifier confidence,
review evidence, VOD footage, broadcast screenshots, cached source pages,
downloaded game artwork, internal notes, and conflict fields.

Hero playtime is derived from reviewed broadcast observations and is
descriptive rather than official league data. Echo copy-target time remains
part of Echo playtime and is also reported separately by copied hero target.

## Corrections

Use the
[data-correction form](https://github.com/IanBosworth/owcs-korea-data/issues/new/choose)
for suspected errors. Include the release version, match, map, current value,
expected correction, and supporting source URLs or timestamps. Do not upload
copyrighted VOD footage.

## License and attribution

Project-controlled dataset material is licensed under
[CC BY 4.0](DATA-LICENSE.md). A suitable attribution is:

> OWCS Korea Hero Meta Tracker dataset by Nuclearmako, licensed under CC BY
> 4.0. Include the release version and canonical release URL.

The license does not cover third-party trademarks, logos, game artwork, VOD
footage, broadcast media, source-page copies, or software source code.

This project is independent and is not affiliated with or endorsed by Blizzard
Entertainment, tournament organizers, broadcasters, or source websites.
