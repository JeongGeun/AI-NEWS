---
layout: post
title: "2026-11-29 DevOps/인프라 데일리 브리핑"
date: 2026-11-29 00:07:00 +0900
categories: [devops]
tags:
  - AI agents
  - API design
  - Ballot SC-081v3
  - CA/Browser Forum
  - Coolify
  - DevOps
  - GitHub Actions
  - IndexNow
  - IoT monitoring
  - Next.js
  - SEO
  - SSL renewal
  - TLS certificates
  - VPS
  - WordPress
  - alert deduplication
  - certificate lifecycle
  - cloud hosting
  - cron
  - crontab
---

> 수집 시각: 2026-11-29 02:09 UTC | 총 8건

## 커뮤니티

### 1. [Cron 작업에서 5분과 35분 설정하는 방법](https://dev.to/ameenusman/how-do-i-set-cron-on-minute-5-and-35-c1e)
**출처**: Dev.to DevOps · **중요도**: 낮음

**한국어 요약**: 이 문서는 crontab에서 5분과 35분마다 작업을 실행하는 방법을 설명합니다. */5 * * * * 표현식은 매 5분(0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55)마다 실행되며, 파일 저장 시간이 아닌 시계 기준으로 동작합니다. 온라인 cron 생성기를 통해 쉽게 설정값을 확인하고 검증할 수 있습니다.

**English Summary**: This tutorial explains how to set cron jobs to run at minutes 5 and 35 using the */5 expression in crontab. The */5 syntax executes every five minutes at fixed clock times (0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55), not relative to when the job was saved. Online cron generators can be used to verify the schedule before deployment.

**핵심 키워드**: crontab, cron scheduler, cron-generator tool, step expressions

### 2. [TLS 인증서 유효기간 단축: 디지털 에이전시의 대응 과제](https://dev.to/instarenewal/shrinking-certificate-lifecycles-renewal-cadence-how-digital-agencies-must-adapt-to-200-day-tls-13dp)
**출처**: Dev.to DevOps · **중요도**: 높음

**한국어 요약**: CA/Browser Forum의 Ballot SC-081v3에 따라 2026년 3월 15일부터 공개 TLS 인증서의 최대 유효기간이 398일에서 200일로 단축된다. 2027년에는 100일, 2029년에는 47일로 계속 단축되며, 이는 연간 갱신 중심의 기존 운영 체계를 근본적으로 변경할 것이다. 디지털 에이전시는 더 짧은 갱신 주기, 멀티년 구독 모델의 마찰, 도메인 검증 재사용 창 축소에 대응해야 한다.

**English Summary**: The CA/Browser Forum's Ballot SC-081v3 mandates TLS certificate maximum validity periods to decrease from 398 days to 200 days starting March 15, 2026, with further reductions to 100 days in 2027 and 47 days in 2029. This change eliminates traditional annual SSL renewal workflows and forces digital agencies to implement tighter certificate management processes, shorter renewal cadences, and new automation strategies.

**핵심 키워드**: CA/Browser Forum, Ballot SC-081v3, TLS certificates, digital agencies, March 15 2026

### 3. [AI 비디오 API 설계: 단일 실패점 제거로 100% 성공률 달성](https://dev.to/xiao_lin_d3a217fb49d23f1b/one-key-seven-routes-zero-manual-retries-designing-an-ai-video-api-that-does-not-fail-3pja)
**출처**: Dev.to DevOps · **중요도**: 높음

**한국어 요약**: AI 비디오 생성 서비스에서 발생하는 업스트림 장애 문제를 해결하기 위해 7개의 독립적인 경로로 라우팅하는 아키텍처를 설계했습니다. 명시적 거부만 실패로 판단하고, 타임아웃은 계속 폴링하며, 모든 경로가 소진될 때만 환불하는 방식으로 사용자에게 100% 성공률을 보장합니다. 결정론적이고 감시 가능한 페일오버 메커니즘을 통해 중복 비용 청구를 방지합니다.

**English Summary**: The article describes an AI video API architecture that maps one public model code to seven independent upstream routes, each with different quotas and protocols. The design uses three safety rules: only explicit rejections count as failures (timeouts trigger continued polling), failed routes are skipped but not retried, and refunds are atomic terminal operations executed only when all routes are exhausted, achieving 100% success rate from the caller's perspective.

**핵심 키워드**: AI video API, routing model, upstream throttling, failover mechanism, atomic refund operation

### 4. [WordPress 기업 사이트를 클라우드 호스팅으로 이전하기](https://dev.to/9904099/ba-yi-you-wordpress-qi-ye-zhan-shi-zhan-qian-dao-zi-ji-de-yun-zhu-ji-le9)
**출처**: Dev.to DevOps · **중요도**: 보통

**한국어 요약**: 이 글은 현재 운영 중인 WordPress 기업 소개 사이트나 해외 판매 사이트를 자신이 관리하는 클라우드 호스트, VPS, 또는 가상 호스팅 패널로 이전하는 방법을 설명합니다. 도메인은 유지할 수 있으며, URL 변경이 필요한 경우 안전한 대체 방법을 제시합니다. 백업, 임포트, DNS 전환, SSL 인증서 발급 등의 과정을 사용자의 서버에서 직접 수행하고 공식 가이드를 참고하도록 권장합니다.

**English Summary**: This tutorial explains how to migrate an existing WordPress business or e-commerce website to self-managed cloud hosting, VPS, or virtual hosting panels while keeping the domain unchanged. It covers backup, import, DNS switching, and SSL certificate setup procedures, with references to official WordPress migration documentation.

**핵심 키워드**: WordPress, cloud hosting, VPS, domain migration, SSL certificate

### 5. [자체 호스팅 배포 완료 후에만 IndexNow 핑 전송하기](https://dev.to/arif_approvavisa/ping-indexnow-only-when-your-self-hosted-deploy-is-actually-live-1obc)
**출처**: Dev.to DevOps · **중요도**: 보통

**한국어 요약**: 자체 호스팅 Next.js 사이트에서 배포 완료 시점을 정확히 감지하여 IndexNow 프로토콜로 검색엔진에 알리는 방법을 소개합니다. 헬스 체크 엔드포인트에서 배포된 커밋을 추적하고, GitHub Action이 해당 커밋이 실제로 라이브가 된 후에만 IndexNow 핑을 전송함으로써 검색엔진이 구 콘텐츠를 크롤링하는 것을 방지합니다.

**English Summary**: This tutorial demonstrates how to properly signal deployment completion to search engines when self-hosting a Next.js application. By implementing a health endpoint that reports the current commit hash and using a GitHub Action to wait for that commit before pinging IndexNow, developers can ensure search engines only crawl updated content, avoiding premature crawling of old pages still being served by the previous container.

**핵심 키워드**: IndexNow, Bing, Yandex, Naver, GitHub Actions, Coolify, FotoKlar

### 6. [자체 머신에서 Claude Code와 Codex를 샌드박스로 실행하기](https://dev.to/potluck/how-to-run-claude-code-and-codex-in-a-sandbox-on-your-own-machines-instead-of-a-hosted-sandbox-4hd5)
**출처**: Dev.to DevOps · **중요도**: 높음

**한국어 요약**: Potluck 도구를 사용하여 호스팅 서비스 없이 자신의 Linux/Mac 머신에서 AI 코딩 에이전트를 안전하게 실행할 수 있습니다. 샌드박스는 호스트 머신, 로컬 네트워크, 다른 샌드박스로부터 완전히 격리되며 자격증명을 보유하지 않습니다. 이는 AI 에이전트가 실행하는 명령어와 패키지 설치로부터 발생할 수 있는 보안 위험을 최소화합니다.

**English Summary**: Users can run AI coding agents like Claude Code and Codex in isolated sandboxes on their own machines using Potluck, eliminating the need for hosted services. The sandbox provides six layers of security: isolating from the host machine, local network, other sandboxes, and storing no credentials by default. This approach protects against potential harm from agent commands while maintaining full control over infrastructure.

**핵심 키워드**: Claude Code, Codex, Potluck, sandbox, VM/container isolation

### 7. [파이프라인 로그 효율적 관리: 구조화된 기록과 집계 분석](https://dev.to/devnote2319/logging-pipeline-runs-without-noise-540tw-20l6)
**출처**: Dev.to DevOps · **중요도**: 보통

**한국어 요약**: 본 문서는 파이프라인 실행 로그를 효율적으로 관리하는 방법을 제시합니다. 각 실행마다 지속 시간과 상태를 포함한 단일 구조화된 기록을 저장하고, 원본 로그를 스캔하는 대신 p50/p95 백분위수를 집계하여 분석하는 접근 방식을 소개합니다. 이를 통해 로그 저장소 부하를 감소시키고 성능 메트릭 도출을 간소화할 수 있습니다.

**English Summary**: This article presents an approach to managing pipeline execution logs by storing a single structured record per run containing durations and statuses, then aggregating p50/p95 percentiles instead of scanning raw logs. This method reduces noise and simplifies performance analysis.

**핵심 키워드**: pipeline, structured logging, p50/p95 metrics, log aggregation

### 8. [IoT 알림 노이즈 90% 감소: 중복 제거와 플랩 억제 기법](https://dev.to/mp3sss31/alert-deduplication-and-flap-suppression-cutting-iot-alert-noise-by-90-5f9i)
**출처**: Dev.to DevOps · **중요도**: 높음

**한국어 요약**: IoT 텔레메트리 파이프라인에서 센서 게이트웨이 장애 시 발생하는 대량의 중복 알림을 6단계 처리 방식으로 92% 감소시킨 사례. 2,000개 센서 플릿에서 하루 14,000건의 이벤트를 1,150건으로 줄이면서 실제 대응 건수는 오히려 증가시켰다. 알림 노이즈는 단순 미관 문제가 아니라 모니터링 시스템 무시로 이어지는 심각한 문제임을 강조.

**English Summary**: A DevOps engineering article demonstrating how alert deduplication and flap suppression techniques reduced IoT telemetry noise by 92% across a 2,000-sensor fleet, cutting daily events from 14,000 to 1,150. The six-layer pipeline approach improved alert-to-incident ratio from 540:1 to a healthy 3-10:1 range, proving that fingerprinting and anomaly filtering are critical for effective monitoring systems rather than cosmetic improvements.

**핵심 키워드**: IoT fleet, 2,000 sensors, 14,000 events/day, 92% reduction, gateway outage, fingerprinting, flap suppression
