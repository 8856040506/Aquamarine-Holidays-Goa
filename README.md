# Aquamarine Holidays Goa — Premium Website

A responsive static website redesign using the existing Aquamarine Holidays Goa brand colours, logo, publicly accessible property photography and the homepage copy currently visible on the original website.

## Preview locally

Open `index.html` in a browser. For best results, use a local static server (for example VS Code Live Server).

## Hero video (important)

The site is configured to use the original hero video at:

`assets/hero-video.mp4`

The original video file was not exposed as a directly downloadable public media URL during the initial website inspection. To preserve the exact original video, place the original MP4 file from the current WordPress media library in `assets/` and name it `hero-video.mp4`. The hero uses the same video file and the separate “Watch Awesome Video” section also points to it. Until that file is added, the existing property image is used as the hero poster/fallback.

## Images and content

The logo and several property photographs are loaded from the existing public Aquamarine Holidays Goa WordPress uploads. This keeps the original files rather than replacing them with stock imagery. For a self-contained GitHub repository, download the original media from the current WordPress Media Library and put it under `assets/`, then update the image URLs in `index.html` to local paths.

The original public property detail pages, Hotels, Quick Pay and Third-Party Services pages remain linked from the navigation/cards for now. The redesigned homepage preserves the homepage's six property cards and visible homepage copy. A complete migration of every long-form property page and private form/payment integration requires the WordPress export/media library and confirmation of the original video file and form/payment endpoints.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `aquamarine-holidays-goa`.
2. Upload the contents of this folder (the files inside this folder, not the folder wrapper).
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. GitHub Pages will provide a public website URL after deployment.

## Before replacing the live website

- Add the original hero MP4.
- Bring all original gallery images into the repository if you want the site fully self-contained.
- Migrate all remaining property detail page copy and galleries.
- Connect the contact form to a form provider or backend (the current prototype uses a mailto fallback).
- Verify Quick Pay and booking links before launch.
- Test mobile, tablet and desktop layouts.

The existing WordPress website is not changed by this project.


## Original brand assets added

- `assets/aquamarine-logo.webp` — supplied Aquamarine Holidays Goa logo.
- `assets/hero-video.mp4` — supplied `villa_2.mp4`, optimized to 720p for practical GitHub hosting while preserving the original footage. It is used in the homepage hero banner and the video section.

The hero video is muted, autoplaying, looping, and inline on supported browsers. The video section below provides playback controls.
