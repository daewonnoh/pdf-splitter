# PDF 분절기 (PDF Splitter)

긴 PDF 문서(원서, 논문집, 매뉴얼 등)의 내장 목차(북마크)를 자동으로 인식하거나, 사용자가 직접 페이지를 보며 챕터를 구성해 원하는 챕터만 골라 개별 PDF 또는 ZIP 파일로 즉시 분할해 주는 **100% 브라우저 로컬 실행 웹앱**입니다.

- **바로 사용하기**: https://daewonnoh.github.io/pdf-splitter/

## 주요 특징

- **서버 전송 0% · 완전 로컬 처리**: 모든 PDF 분석과 분할이 사용자 브라우저 메모리 내에서만 이루어집니다.
- **자동 목차(Outline) 인식**: PDF 내장 북마크를 읽어 챕터 목록과 페이지 범위를 자동 구성합니다.
- **실시간 PDF 미리보기 & 수동 설정**: 북마크가 없는 PDF에서도 우측 실시간 뷰어로 페이지를 확인하며 원클릭(`현재 페이지 입력`)으로 챕터를 나눌 수 있습니다.
- **이중 다운로드 지원**: 분할 완료 후 **전체 ZIP 일괄 다운로드**와 **챕터별 개별 PDF 즉시 다운로드**를 모두 지원합니다.

## 로컬 실행 방법

```bash
npm install
npm run dev
```

## 프로덕션 빌드

```bash
npm run build
```

## GitHub Pages 배포

1. 이 저장소를 GitHub에 푸시합니다 (`main` 브랜치).
2. GitHub 저장소의 **Settings > Pages > Source**에서 **GitHub Actions**를 선택합니다.
3. `.github/workflows/deploy.yml` 워크플로가 자동으로 빌드 및 배포를 수행합니다.

## 라이선스

[MIT License](LICENSE)
