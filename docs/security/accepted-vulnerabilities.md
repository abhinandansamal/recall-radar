# Accepted vulnerabilities

The dependency audit (`make audit`, CI step "Dependency audit") fails on every known CVE.
A finding is skipped only when it is listed here with a reason, and only until its review date.
When a fixed version is released, Dependabot opens an upgrade PR; after it is merged, remove
the entry here and the `--ignore-vuln` flag in `.github/workflows/ci.yml` and the `Makefile`.

| CVE | Package | Why it does not affect us | Accepted | Review by |
|-----|---------|---------------------------|----------|-----------|
| CVE-2026-137940 | pillow 13.0.0 (no fixed version yet) | The crash is in `ImageMath` integer divide and modulo on crafted 32-bit TIFF images. We never call `ImageMath`: `rr_ingest.images` only opens photos (with the decompression-bomb guard), reads size and format, and computes a difference hash (grey scale, resize). | 2026-12-27 | 2027-01-31 |
