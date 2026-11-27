# RebaMovie Downloader

A mobile-first static companion website for opening/downloading **direct media-file URLs** that the user owns or is authorised to download.

## Deploy with GitHub Pages (phone-friendly)

1. Open your repository: https://github.com/Elohe978/rebamovie-downloader
2. Choose **Add file → Upload files**.
3. Upload `index.html` from this project ZIP (and optionally this README).
4. Commit to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main`, folder `/ (root)`, then **Save**.
8. Wait for the Pages URL shown in Settings → Pages.

## Important limitation

A RebaMovie movie-page URL is not the same as a direct MP4 URL. This static site does not scrape hidden player URLs, bypass DRM, evade login/access controls, or download content without permission. For integration with RebaMovie, its owner/operator must provide an authorised API or direct download endpoint. Cross-origin restrictions and the media host's download policy may also affect browser downloads.

## Current MVP

- Responsive dark cinematic interface.
- Validates HTTP/HTTPS links.
- Opens direct media links for browser download.
- No server, API keys, or Supabase credentials required.

MP3 conversion and a movie catalogue require an authorised media source and a backend or browser-side conversion pipeline; they are not included in this minimal first release.
