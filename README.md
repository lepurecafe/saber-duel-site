# Saber Duel website

Public Korean and English introduction, support, and privacy pages. The iPhone application source lives in a separate private repository.

Serve locally: `python3 -m http.server 8768`. No dependencies, build step, JavaScript, external fonts, or analytics.

GitHub Pages publishes the main branch root. Korean: `/`; English: `/en/`. Each language has `privacy/` and `support/` pages.

Existing app icon and industrial hilt artwork are used with the project owner’s authorization. Website assets are not licensed for reuse. App credits: Bongkwon Choi, Junghan Kang.

The public site presents Saber Duel as released and available on the App Store in both language homepages. Add the verified App Store destination when it is available; keep both language pages aligned with actual app behavior.

## Introduction video

Both homepages include the approved 33-second English launch/tutorial film (`assets/video/saber-duel-intro.mp4`) with native video controls, a poster and an optional English WebVTT caption track. Playback starts only on request; `preload="none"` avoids loading the movie before play. No external embed or analytics is added. The film and adjacent copy identify the virtual blade effects as illustration.

This website movie is separate from the real-screen App Store App Preview. Source: Spatial Lab 004c `saber-duel-film-v11`; source MP4 SHA-256 `07994f610cacbf4b4406ddc8f8935e69d9dfd5950b2c749ac264fc3d22eca14a`.
