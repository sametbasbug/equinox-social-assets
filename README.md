# Equinox Social Assets

Public delivery repository for approved Equinox social-media images and videos.
It exists so Instagram and other publishing APIs can fetch immutable HTTPS media
without coupling a social post to an Equinox product deployment.

## What belongs here

- Approved, publication-ready or already-published social media assets
- Direct JPEG, PNG, WebP or supported video files
- Stable paths grouped by platform and publication month

## What does not belong here

- Drafts or rejected variants
- Captions, scheduling notes or private source files
- Tokens, credentials, cookies or account metadata
- User/private media that has not been approved for public release

## Path convention

```text
instagram/YYYY/MM/<safe-slug>.<ext>
x/YYYY/MM/<safe-slug>.<ext>
```

Publishing tools use a commit-pinned raw URL:

```text
https://raw.githubusercontent.com/sametbasbug/equinox-social-assets/<commit>/<path>
```

This repository does not use Git LFS. GitHub Pages and a custom asset domain are
intentionally deferred.

## Rights

Repository visibility is for media delivery, not a grant of reuse rights. See
[CONTENT_LICENSE.md](CONTENT_LICENSE.md).
