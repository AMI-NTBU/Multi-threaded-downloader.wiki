
Make mt-downloader works in browser
-----------------------------------

- Original version [demo](https://github.com/AMI-NTBU/Multi-threaded-downloader/blob/wip/indexedDB/demo/NewDownload.js)
- Browser version [demo](https://github.com/AMI-NTBU/Multi-threaded-downloader/tree/wip/indexedDB/demo/webpackDl)

Doing this by

 1. split file systeam from original and browser
- [x] interfaces split

 2. implement the interfaces in `src/lib/IndexedDb.js`
- [x] requestBody
- [x] requestHead
- [x] fsOpen
- [x] fsWrite (2 Days)
- [ ] fsTruncate (0.5 Day)
- [x] fsRename (0.5 Day)
- [ ] issue fix (2 Days)