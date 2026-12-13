# seerr-release-badges

A patch for [Seerr](https://github.com/seerr-team/seerr) that shows on every poster whether a movie is already out on digital, still in theaters or not released yet. A GitHub Action rebuilds the Docker image for each new Seerr release.

My family requests movies through Seerr. Many of them were still in theaters, so the request just sat there. Now the poster tells them if a movie is out for home viewing yet.

## What it adds

On posters, next to the Movie or Series label:

| Badge | Meaning |
| --- | --- |
| **Digital** (green) | Released on digital or physical media |
| **In theaters** (orange) | In theaters, no digital release yet |
| Cloud icon and a date (teal outline) | Digital release scheduled |
| Ticket icon and a date (orange outline) | Theatrical release scheduled |
| **Aired** (green) | Series that started airing |
| Calendar icon and a date (teal outline) | Series not aired yet |

- Release dates come from TMDB. They count the Discover region of the user, or of the server, plus the United States.
- Without a digital date on TMDB, a movie counts as digital 120 days after its theatrical release. The movie page says it is an estimate.
- The badge goes away once Seerr shows a status for the title (requested, processing, available).
- Movie and series pages show the full sentence above the title, for example "Digital release on December 3, 2026".
- Labels exist in English and French.

## How it works

- `patches/release-badges.patch` holds the whole change. It adds an API route, `GET /api/v1/movie/{movieId}/homerelease`, which reads the TMDB release dates already cached for the movie page, and the badge used on posters and media pages. Unit tests cover the release logic.
- `.github/workflows/build.yml` runs every day. When Seerr has a release with no image yet for the current patch, it checks out the official source, applies the patch, runs the type check and the tests, builds Seerr's own Dockerfile and pushes the image to `ghcr.io/awallez/seerr-release-badges`.
- If a Seerr release changes the lines the patch touches, the run fails and nothing is published. The previous image stays in place until the patch is updated.

## Use it

Swap the image in your Compose file:

```yaml
services:
  seerr:
    image: ghcr.io/awallez/seerr-release-badges:latest
```

Configuration and database stay the same as with the official image, so going back is a one-line change.

Tags: `latest`, the Seerr version (for example `v3.5.2`), and the Seerr version followed by a hash of the patch. Images are built for amd64 only.

## License

MIT, like Seerr.
