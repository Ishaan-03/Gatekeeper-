# Image before / after

Measured with Trivy during the first hardening of the image.

BEFORE (python:3.10, full image, root user, no multi-stage)
- Size: 1.11 GB
- Vulnerabilities (HIGH+CRITICAL): 344 (325 HIGH, 19 CRITICAL)

AFTER (python:3.13-slim, multi-stage, non-root, pinned by digest)
- Size: 125 MB (89% smaller)
- Vulnerabilities (HIGH+CRITICAL): 46 (46 HIGH, 0 CRITICAL)
- 44 were Debian OS packages with no fix available at the time
- 2 were in libraries bundled inside pip. pip has since been removed from the image

The base image digest has been updated since. The pipeline blocks any High or Critical finding that has a fix.
