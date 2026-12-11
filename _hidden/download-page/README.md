# GRABBIT Analyzer 다운로드 페이지 (비공개 보관)

`_` 로 시작하는 폴더는 GitHub Pages(Jekyll) 가 사이트에 올리지 않는다.
다시 공개하려면 두 파일을 `GrabbitAnalyzer/` 로 옮긴다
(페이지가 같은 폴더의 `version.json` 을 읽는다):

    git mv _hidden/download-page/index.html GrabbitAnalyzer/index.html
    git mv _hidden/download-page/plainbit-logo.png GrabbitAnalyzer/plainbit-logo.png
