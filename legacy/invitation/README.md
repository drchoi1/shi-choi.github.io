# Invitation phase archive

Captured on 2026-12-31 from commit `46f2739e68fd5be43c07cdd25ad6bf36cc3a99b7`.

This folder holds copies of the invitation landing page, the English, Korean, and Chinese pages, their i18n source and build scripts, the CSS and JavaScript, and the hotel reservation forms. The live files at the repository root are the execution-phase working version. Make new site changes there, not in this archive.

This folder is a source snapshot, not a standalone website. Its pages still use root-relative asset and language links. The commit above is the complete invitation-phase restore point, including every image, font, and other asset without duplicating the large media library here.

To recover the complete invitation version in a separate empty directory:

```sh
git archive 46f2739e68fd5be43c07cdd25ad6bf36cc3a99b7 | tar -x -C /path/to/empty/directory
```

This repository is public; this archive is a versioned backup, not private storage.
