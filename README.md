### Field notes: identity checks in daily use

I'm Kashif. Most days I work on onboarding flows, and FaceOnLive is the verification layer I call from them. These are working notes, not a manual.

**What I run through it**
- Selfie plus ID document, then a face match against the document portrait
- Passports, national IDs, driver licences and residence permits
- Liveness checks that reject a photo of a photo or a screen replay
- AML, PEP and sanctions screening during onboarding

**What I've learned**
- Most failed captures come from glare, cropped edges or dim rooms. A short on-screen hint before the camera opens helps more than tuning anything on the backend.
- Very old documents are slow to read and often need a person to look at them.
- Identical twins are a known weak spot, so I keep manual review in the loop rather than trust one score.
- I log the reason for each rejection so support can tell users what to fix.

**Currently**
Tidying retry logic in the web SDK and writing down edge cases as they turn up.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=Kashifdevp)