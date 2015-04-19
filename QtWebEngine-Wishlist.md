## List of useful features missing from _QtWebEngine_ as of _Qt 5.4_ from point of view of web browser

Roughly ordered from _must have_ to _would be nice to have_.

Most of this stuff was already available in _QtWebKit_ in one way or another.

Some items are partially overlapping, like full control over network requests and API to set User Agent.

 1. `QNetworkCookieJar` support per `QWebEnginePage` (to replace need for full `QNetworkAccessManager` integration);
 2. ability to intercept and modify network requests (set and unset headers, modify target) per `QWebEnginePage`, required by content blocking, detailed page loading statistics, as substitute for ability to set User Agent etc.;
 3. dedicated API to set User Agent per `QWebEnginePage`;
 4. `QAbstractNetworkCache` support per `QWebEnginePage` (to replace need for full `QNetworkAccessManager` integration) or equivalent (simply setting storage paths might be not enough);
 5. more privileged `QWebEnginePage::runJavaScript()`, allowing to [modify history without restrictions](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history) (to allow to restore session) or sane equivalent of `>>` operator of `QWebHistory` plus `QWebHistoryItem::setUserData()`, also it would be nice to get signal emitted when current index is changed / history is modified;
 6. ability to set proxy per `QWebEnginePage`;
 7. user style sheets per `QWebEnginePage`;
 8. sane API for spell checking;
 9. web inspector support;
 10. `QWebEngineSettings::WebAttribute` attribute for enabling private mode;
 11. equivalent of `QWebPage::acceptNavigationRequest()` (it would be nice to have pointer to POST data or something like that, to avoid need for [ugly workarounds](https://github.com/Emdek/otter/commit/5c8970bb7c965c7b25c8043f9d350c75ecec8fe2));
 12. `QWebEnginePage::WebAction` to copy image or ability to execute `canvas.toDataURL()` without [errors](http://stackoverflow.com/questions/14438377/unable-to-get-image-data-from-canvas-because-the-canvas-has-been-tainted-by-cros);
 13. equivalent of `QWebPage::StopScheduledPageRefresh`, maybe with proper API to get and set value;
 14. sane way to [handle mouse events](https://bugreports.qt.io/browse/QTBUG-43602);
 15. support for [fullscreen requests](https://developer.mozilla.org/en-US/docs/Web/API/Element.requestFullScreen);
 16. more flags for `QWebEnginePage::FindFlags`;
 17. custom error pages;
 18. equivalent of `QWebSettings::setMaximumPagesInCache()` per `QWebEnginePage`;
 19. API to get scrollbar geometry;
 20. equivalent of `QWebPage::swallowContextMenuEvent()` (`QPoint` as parameter should be enough);
 21. equivalent of `QWebPage::undoStack()`;
 22. equivalent of *Qt WebKit bridge*;
 23. equivalent of `qWebKitVersion()`;
 24. equivalent of `QWebPage::printRequested()`.
 25. possibility to use within a QGraphicsView (without going through the need to use QGLWidget)