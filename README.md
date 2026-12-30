# Travelbook

I'll be spending a good chunk of 2027 traveling through Europe and the Balkans, and I wanted somewhere to put it that I can look back on to remember where I've been and what I've done.

It's also how I'm getting deeper into AWS and Terraform. I'm building it properly and in the open, with the hope that anybody can spin it up for themselves, make the changes they want and track where they've been too.

**Status:** early days. I've confirmed I can pull photos, locations and captions from the API. Building out the infrastructure is next.

## The plan

1. I upload my favorite photos to PixelUnion (hosted Immich) and add an optional caption.
2. A scheduled Lambda pulls them in, strips the metadata, blurs locations to the nearest town and resizes them.
3. Those cleaned-up copies go into a private S3 bucket and are served through CloudFront. The originals stay in PixelUnion.

## Built with

- AWS (S3, CloudFront, Lambda)
- Terraform for all the infrastructure
- GitHub Actions for deployments

## Privacy

No keys, Terraform state, raw photos or exact locations go in this repo. Posts are delayed, so the map shows where I've been, not where I am.
