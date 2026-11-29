# PDFVoca

강의 PDF를 읽다가 멈춘 단어를 다시 연습할 수 있도록 만든 Android 단어장 프로젝트다. 서버에서는 강의 자료에서 주요 단어를 추출하고, 앱에서는 영단어의 뜻이나 설명 속 빈칸에 들어갈 용어를 맞힌다.

![강의 자료에 표시한 줄이 종이 단어 카드로 분리되고, 같은 카드가 스마트폰 학습 화면으로 들어가는 삽화](docs/assets/lecture-to-flashcards.webp)

## 강의 자료가 단어장이 되는 과정

1. **글자를 읽는다.** Node.js 모듈이 PDF를 페이지별 이미지로 변환하고 Google Cloud Vision OCR로 텍스트를 읽는다. 한국어 텍스트는 영어로 번역해 키워드 추출에 사용한다. [페이지 변환](NodeJsServer/pdf2img/pdf2img.js) · [OCR](NodeJsServer/pdf2img/ocr.js)
2. **주요 단어를 고른다.** 번역된 텍스트에 TF-IDF를 적용하고 제외어를 걸러 상위 10개 단어와 점수를 뽑는다. MySQL 저장과 과목에 맞는 설명 생성도 별도 모듈에 있다. [키워드 추출](NodeJsServer/pdf2img/tfidf.js) · [서버 모듈 목록](NodeJsServer/pdf2img/)
3. **두 가지 방식으로 연습한다.** 영단어 모드는 영어 단어를 보고 한국어 뜻을 입력한다. 설명 모드에서는 “문자열을 나타내는 클래스” 같은 빈칸 문제에 `String`처럼 용어를 입력한다. [영단어 퀴즈](app/src/main/java/com/cookandroid/pdfvoca/EngStudyActivity.java) · [빈칸 퀴즈](app/src/main/java/com/cookandroid/pdfvoca/ExplainStudyActivity.java)

## 앱과 서버 살펴보기

**Android 앱.** Android Studio에서 저장소 루트를 연다. 앱 모듈은 SDK 34로 빌드하고 최소 API 24를 대상으로 한다. 공개 버전은 강의 목록과 두 퀴즈의 문항을 Java 코드에 담고 있어, 앱의 학습 화면과 채점 방식을 코드에서 바로 확인할 수 있다. [앱 설정](app/build.gradle.kts) · [강의 목록](app/src/main/java/com/cookandroid/pdfvoca/LibraryActivity.java)

**Node.js 서버.** 공개된 진입 함수는 준비된 번역 파일로 키워드를 추출해 DB 저장 함수를 호출한다. PDF 변환·OCR·번역 호출은 이 함수 안에서 주석 처리되어 있다. 전체 처리 과정을 실행하려면 각 모듈의 입력 파일 경로와 Google Cloud 인증, MySQL 연결을 준비한다. [서버 진입 함수](NodeJsServer/pdf2img/index.js) · [서버 패키지](NodeJsServer/pdf2img/package.json)

## 발표와 제작 기록

김정훈이 한성대학교 강의 자료에서 낯선 단어를 복습하기 위해 만든 프로젝트다. 시연 영상에서는 로그인부터 단어 등록과 문제 풀이까지 화면 흐름을 볼 수 있다. [발표 영상](https://www.youtube.com/watch?v=tlw3Ll2IDAA&t=18s) · [초기 설계와 화면 기록](https://github.com/thuygom/pdf2keyword/blob/0c5e2556c9312b207f4a488ded500695e3c21094/readme.md)
