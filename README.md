# PDF Toolkit

A set of 28 PDF and image tools that run in your browser. Merge, split, rotate, watermark, password-protect and convert files **without uploading them anywhere**. There is no sign-up, no watermark on your files and no usage limit.

**[Open PDF Toolkit](https://mohsinakh.github.io/pdf-toolkit/)** · [Privacy policy](https://mohsinakh.github.io/pdf-toolkit/privacy.html)

![The PDF Toolkit home page](docs/home.png)

## Tools

| Group | Tools |
|---|---|
| **Organize** | Merge, split, reorder, extract pages, delete pages, insert blank pages |
| **Edit** | Rotate, crop, watermark, page numbers, duplicate pages, flip \*, resize pages \*, several pages per sheet, edit metadata |
| **Optimize** | Compress \*, remove blank pages, grayscale \*, flatten forms, PDF info |
| **Convert** | PDF to images \*, images to PDF, text to PDF, extract images \* |
| **Security** | Add a password, remove a password you know |
| **Images** | Compress, convert between PNG, JPEG and WebP |

\* Not working at the moment. See [known issues](#known-issues).

## Known issues

Tested on a fresh build in Chrome in December 2026: 22 of the 28 tools work.

- **Compress, grayscale, flip, resize and PDF to images** stop with `destroy is not a function`. The function that opens the PDF (`withPdfjs` in `src/main.js`) closes it with a call that the installed pdf.js version no longer has.
- **Extract images** always reports that no images were found.

Four of those tools (compress, grayscale, flip and resize) also redraw each page as a picture, so text in their output cannot be selected or searched.

## Privacy

Your files are read and processed by JavaScript on your own device, and there is no server to send them to. The page itself does contact other services:

- **Google Analytics** counts visits.
- **Google Fonts** supplies the typeface.
- **jsDelivr** supplies a script when you use Compress Image. Your image is not sent.

You can check this in your browser's network tab while you use a tool.

## Run it locally

You need Node.js 20.19 or later.

```bash
git clone https://github.com/mohsinakh/pdf-toolkit.git
cd pdf-toolkit
npm install
npm run dev        # local server
npm run build      # production build in dist/
```

Every push to `main` is built and published to GitHub Pages by [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

## How it is built

Plain JavaScript and [Vite](https://vite.dev), with no framework.

| Library | Used for |
|---|---|
| [pdf-lib](https://github.com/Hopding/pdf-lib) | Building and editing PDFs |
| [@cantoo/pdf-lib](https://github.com/cantoo-scribe/pdf-lib) | Adding and removing passwords |
| [pdf.js](https://mozilla.github.io/pdf.js/) | Drawing pages, for the tools that turn them into images |
| [JSZip](https://stuk.github.io/jszip/) | Downloading several files as one ZIP |
| [browser-image-compression](https://www.npmjs.com/package/browser-image-compression) | Compressing images |

Almost everything is in [`src/main.js`](src/main.js). To add a tool:

1. Describe it in the `TOOLS` list: group, icon, title, instructions and accepted file type.
2. Add its options to `buildControls`, if it has any.
3. Write the function that does the work, and call it from `runTool`.

---

[Mohsin Abbas](https://github.com/mohsinakh) · [Portfolio](https://mohsinkhan.online) · [LinkedIn](https://www.linkedin.com/in/mohsin-abbas-7252b126b)
