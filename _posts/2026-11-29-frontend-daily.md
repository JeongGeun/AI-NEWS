---
layout: post
title: "2026-11-29 프론트엔드 데일리 브리핑"
date: 2026-11-29 00:07:00 +0900
categories: [frontend]
tags:
  - 3D graphics
  - Algorithm
  - Calendar arithmetic
  - DPI
  - Four Pillars
  - JavaScript
  - PNG
  - Saju
  - WebAssembly
  - WebGL
  - audio-editing
  - barcode
  - browser-based tool
  - browser-tools
  - client-side
  - client-side processing
  - client-side-tools
  - content-creation
  - developer-tools
  - ffmpeg.wasm
---

> 수집 시각: 2026-11-29 02:04 UTC | 총 8건

## 커뮤니티

### 1. [PNG 파일의 DPI 메타데이터: Word에서 인식되지 않으면 무용지물](https://dev.to/fancy39_9841cbc02f99f729c/your-600-dpi-png-is-not-600-dpi-until-word-believes-it-5160)
**출처**: Dev.to JavaScript · **중요도**: 보통

**한국어 요약**: 고해상도 PNG 이미지도 pHYs 청크라는 DPI 메타데이터가 없으면 Microsoft Word 등의 애플리케이션에서 의도한 크기로 출력되지 않는다. 픽셀 차원과 인쇄 차원의 차이를 이해하고, 바코드 같은 정밀한 출력물은 충분한 픽셀 수와 함께 정확한 DPI 정보를 포함해야 한다.

**English Summary**: A PNG file's pixel dimensions alone don't determine its print size in applications like Microsoft Word—the pHYs chunk containing DPI metadata is essential. For precision-critical outputs like barcodes, both adequate pixel resolution and embedded physical dimension information are necessary to ensure correct magnification and functionality.

**핵심 키워드**: PNG format, pHYs chunk, Microsoft Word, DPI/resolution, barcode

### 2. [JavaScript로 사주 일주와 시주 계산하기](https://dev.to/saju_lucky/computing-saju-day-and-hour-pillars-in-javascript-and-the-2300-problem-2k34)
**출처**: Dev.to JavaScript · **중요도**: 보통

**한국어 요약**: 본 글은 한국의 사주(四柱)의 일주(日柱)와 시주(時柱)를 JavaScript로 계산하는 방법을 설명합니다. 천간 10개와 지지 12개의 조합으로 이루어진 60갑자 주기를 활용하여 날짜를 계산하며, 23시부터 자정 사이의 생시에 대한 엣지 케이스를 다룹니다. sxtwl 라이브러리와 1900~2100년의 3,000개 무작위 날짜에 대해 검증하여 완벽한 일치를 확인했습니다.

**English Summary**: This article demonstrates how to calculate the day and hour pillars of Saju (Korean Four Pillars of Destiny) using JavaScript, leveraging the 60-day cycle of Heavenly Stems and Earthly Branches. It addresses the critical edge case of births between 23:00 and midnight that causes discrepancies between apps, with validation against the sxtwl library across 3,000 dates spanning 200 years.

**핵심 키워드**: Saju, Heavenly Stems, Earthly Branches, Julian Day Number, 60-day cycle, sxtwl library

### 3. [인도 금융인을 위한 무료 FIRE 계산기 개발](https://dev.to/flowrecover/western-usd-calculators-break-on-6-indian-inflation-so-i-built-a-free-zero-login-inr-j2a)
**출처**: Dev.to JavaScript · **중요도**: 보통

**한국어 요약**: 개발자가 미국 중심의 4% SWR 계산기가 인도의 높은 인플레이션(6%)을 반영하지 못하는 문제를 발견하고, INR 기반의 무료 브라우저 시뮬레이터를 개발했습니다. 500회 몬테카를로 시뮬레이션, EPF 매칭, PPF/NPS 80CCD 버킷, 월별 주식 SIP를 지원하며 로그인 없이 100% 브라우저에서 실행됩니다. 사용자들이 인도 시장에 맞는 실질 수익률과 SWR을 공유하도록 유도합니다.

**English Summary**: A developer created a free, browser-based FIRE (Financial Independence, Retire Early) calculator specifically calibrated for India, addressing limitations of US-centric 4% SWR calculators that don't account for India's 6% inflation. The tool runs 500 Monte Carlo simulations, supports Indian investment vehicles (EPF, PPF, NPS), and displays retirement scenarios in INR with purchasing power parity, requiring zero login.

**핵심 키워드**: FIRE, SWR (Safe Withdrawal Rate), INR, Monte Carlo simulation, EPF, PPF, NPS

### 4. [라호르: 브라우저에서 도시 전체를 작은 행성에 담다](https://dev.to/abdullah_haroon_092cf10d3/lahore-a-city-of-stories-i-put-a-whole-city-on-a-tiny-planet-in-the-browser-1fe6)
**출처**: Dev.to JavaScript · **중요도**: 보통

**한국어 요약**: 개발자가 파키스탄 라호르 도시를 3D 소행성 탐험 게임으로 구현한 프로젝트입니다. 웹 브라우저에서 라호르의 왕실 거리, 모스크, 요새 등 주요 랜드마크를 돌아다니며 탐험할 수 있으며, 카메라 트릭, 절차적 생성 코드, 툰 렌더러 등 다양한 웹 기술이 적용되었습니다.

**English Summary**: A developer created an interactive 3D exploration game featuring Lahore city wrapped around a tiny planet in a browser tab. The project showcases advanced web technologies including procedural city generation, toon rendering, and Cloudinary integration, allowing users to explore landmarks like the Shahi Guzargah, Lahore Fort, and Badshahi Mosque.

**핵심 키워드**: Lahore, Dev.to, Cloudinary, Shahi Guzargah, three.js (implied)

### 5. [브라우저에서 작동하는 비디오 압축기 개발기 (ffmpeg.wasm)](https://dev.to/myclipdownloader/how-i-built-a-video-compressor-that-runs-entirely-in-the-browser-ffmpegwasm-3lc9)
**출처**: Dev.to JavaScript · **중요도**: 보통

**한국어 요약**: 개발자가 ffmpeg.wasm을 활용하여 서버 업로드 없이 브라우저에서만 작동하는 영상 압축 도구를 만들었다. 파일이 사용자 기기를 벗어나지 않아 프라이버시를 보장하고, 목표 파일 크기에 맞춰 비트레이트를 역산하는 알고리즘을 적용했다. WebAssembly 활용으로 네이티브 FFmpeg 성능은 아니지만 몇 분 길이의 영상 처리에는 충분하다.

**English Summary**: A developer built an in-browser video compressor using ffmpeg.wasm that processes files entirely on the client side, eliminating upload times and privacy concerns. The tool uses a reverse-calculation algorithm to hit specific file size targets (8, 10, 25, 50 MB) rather than bitrate sliders, optimizing audio and video encoding within the size budget.

**핵심 키워드**: ffmpeg.wasm, MyClipDownloader, WebAssembly, video encoding

### 6. [브라우저 기반 파일 비교 도구: 서버 업로드 없는 로컬 처리](https://dev.to/showprosoftware/3-zero-upload-file-browser-workflows-2026-11-29-1m1n)
**출처**: Dev.to WebDev · **중요도**: 보통

**한국어 요약**: ShowPro Software에서 제공하는 클라이언트 측 브라우저 도구로 JSON, 설정 파일, 비즈니스 문서를 로컬에서 비교 분석할 수 있습니다. 서버 업로드 없이 사용자 머신에서만 처리되어 데이터 보안과 프라이버시를 보장합니다. 오프라인에서도 사용 가능한 파일 비교 워크플로우를 소개하는 개발자 가이드입니다.

**English Summary**: ShowPro Software offers zero-upload browser-based tools for comparing JSON and configuration files locally without server transmission. The tools run entirely client-side in the browser, ensuring data privacy and offline functionality for business documents and archives.

**핵심 키워드**: ShowPro Software, JSON comparison, client-side processing

### 7. [브라우저 기반 무업로드 이미지 처리 워크플로우 3가지](https://dev.to/showprosoftware/3-zero-upload-image-browser-workflows-2026-11-29-cfc)
**출처**: Dev.to WebDev · **중요도**: 보통

**한국어 요약**: ShowPro Software에서 제공하는 클라이언트 사이드 이미지 처리 도구들을 소개하는 기사입니다. 개인정보 보호를 위해 서버 업로드 없이 브라우저에서만 실행되는 이미지 압축 도구를 활용한 워크플로우를 다룹니다. DS-160, 여권, 채용 포털 등에서 요구하는 100KB 이하의 JPG/PNG/WebP 이미지 압축을 로컬에서 처리할 수 있습니다.

**English Summary**: This article presents three zero-upload image browser workflows using ShowPro Software tools that run entirely client-side without server uploads. It focuses on locally compressing images (JPG/PNG/WebP) to under 100KB for use on platforms like DS-160, passport applications, and job portals while maintaining user privacy.

**핵심 키워드**: ShowPro Software, DS-160, image compression, client-side processing

### 8. [브라우저에서 무료로 Party.San 영상 오디오 편집하기](https://dev.to/zjch022/how-to-trim-audio-for-a-partysan-video-free-in-your-browser-1iko)
**출처**: Dev.to WebDev · **중요도**: 낮음

**한국어 요약**: Party.San 녹음의 오디오를 브라우저 기반 도구 AudioCutter로 무료로 편집하는 방법을 설명합니다. 로컬 처리 방식으로 파일 업로드 없이 MP3, WAV, M4A 등 주요 포맷을 지원하며, 도입부 채팅, 곡 사이의 공백, 아웃트로 등을 간단히 제거할 수 있습니다. 페이드 효과 추가 및 개별 곡 분할도 가능하여 최종 영상 편집에 활용할 수 있습니다.

**English Summary**: A tutorial on trimming audio recordings from Party.San events using AudioCutter, a free browser-based tool. The guide walks through removing intro chatter, inter-song gaps, and outros while preserving natural-sounding transitions, with local processing ensuring no file uploads to external servers.

**핵심 키워드**: AudioCutter, Party.San, audio trimming, browser-based tools
