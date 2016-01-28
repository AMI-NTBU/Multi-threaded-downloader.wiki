
Make mt-downloader works in browser
-----------------------------------

- Original version [demo](https://github.com/AMI-NTBU/Multi-threaded-downloader/blob/wip/indexedDB/demo/NewDownload.js)
- Browser version [demo](https://github.com/AMI-NTBU/Multi-threaded-downloader/tree/wip/indexedDB/demo/webpackDl)

Doing this by

 1. split file system from original and browser
- [x] interfaces split

 2. implement the interfaces in `src/lib/IndexedDb.js`
- [x] requestBody
- [x] requestHead
- [x] fsOpen
- [x] fsWrite
- [ ] fsTruncate
- [x] fsRename

 3. implement the interfaces in `src/lib/WebFS.js`
- [x] requestBody
- [x] requestHead
- [x] fsOpen
- [x] fsWrite
- [x] fsTruncate
- [x] fsRename

 4. test it in some environments
- [x] Chrome Browser
- [x] Firefox
- [x] Chromebit
- [ ] WebOS

 5. multithreading
- [ ] multithreading