<!-- BEGIN ZUKU OFFICIAL BRAND -->
<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://zuku.kr/">
    <picture>
      <source media="(prefers-color-scheme: dark)"
        srcset="https://raw.githubusercontent.com/zukuapp/.github/main/docs/branding/zuku-logo-dark.png">
      <img src="https://raw.githubusercontent.com/zukuapp/.github/main/docs/branding/zuku-logo-light.png"
        alt="ZUKU" width="320">
    </picture>
  </a>
</p>
<p align="center">ZUKU - 내가 불러 일으키는 새로운 창작.</p>
<!-- markdownlint-enable MD033 MD041 -->
<!-- END ZUKU OFFICIAL BRAND -->

<!-- markdownlint-disable MD013 MD033 -->
<p align="center">
  <a href="https://zuku.kr/w/updates"><img alt="ZUKU 엔진 Shizuku III" src="https://img.shields.io/badge/ZUKU-Shizuku%20III-00BCF2"></a>
  <img alt="CoreEngine XP" src="https://img.shields.io/badge/CoreEngine-XP-EC008C">
</p>
<!-- markdownlint-enable MD013 MD033 -->

<p align="center">
  <a href="https://zukuapp.github.io/docs/">공식 개발 문서</a> ·
  <a href="../docs/getting-started.md">시작하기</a> ·
  <a href="../docs/repository-map.md">저장소 지도</a> ·
  <a href="../docs/architecture.md">공개 아키텍처</a> ·
  <a href="../CONTRIBUTING.md">기여 안내</a>
</p>

# ZUKU 개발자 허브

ZUKU는 Trecillo(트레실로)가 만드는 창작 미디어 플랫폼입니다. 현재 엔진은 10세대 **Shizuku III**(CoreEngine XP)입니다.
판별 변경 사항은 [업데이트 내역](https://zuku.kr/w/updates)에 있습니다.

## 서비스

| 서비스 | 내용 | 주소 |
| --- | --- | --- |
| SPEAK | 커뮤니티와 스레드 | <https://zuku.kr/b> |
| HYPE | 그림·사진·영상·인터랙티브 작품 | <https://zuku.kr/h> |
| SWIPE | 24시간 동안 공개하는 글·사진·짧은 브이로그 | <https://zuku.kr/s> |
| JUMP | 브라우저 게임 | <https://zuku.kr/g> |
| ZUKU AI Studio | AI와 대화하며 만드는 브라우저 게임 | <https://aist.zuku.kr/> |

## 작업별 시작 문서

| 하려는 일 | 저장소·문서 |
| --- | --- |
| HTML5 게임을 ZWF2 패키지로 만들어 로컬에서 검사하기 | [`zwf`](https://github.com/zukuapp/zwf) — [5분 입문](../docs/getting-started.md) · [ZWF2 명세](https://github.com/zukuapp/zwf/blob/main/SPEC.md) |
| Jump 게임의 패키지 필드와 실행 계약 확인하기 | [`zuku-engine-next2d`](https://github.com/zukuapp/zuku-engine-next2d) — [매니페스트 스키마](https://github.com/zukuapp/zuku-engine-next2d/blob/main/schemas/jump-manifest.schema.json) · [런타임 계약](https://github.com/zukuapp/zuku-engine-next2d/blob/main/contracts/jump-runtime.contract.json) |
| ZGIS 스크립트로 2D·3D 게임 만들기 | [ZGIS 개발 문서](https://docs.zuzunza.com/) — [빠른 시작](https://docs.zuzunza.com/getting-started/) |
| CLI로 게임을 생성·검증·패키징·업로드하기 | [`zukujs-cli`](https://github.com/zukuapp/zukujs-cli) — [README](https://github.com/zukuapp/zukujs-cli/blob/main/README.md) |
| 실제 서비스 API 연동하기 | [ZUKU API 가이드](https://docs.zuzunza.com/authentication/) |
| 공개 API 설계 초안 살펴보기 | [`zuku-api`](https://github.com/zukuapp/zuku-api) — [OpenAPI 3.1 초안](https://github.com/zukuapp/zuku-api/blob/main/spec/zuku-api-v1.yaml) |
| ZUKBOX로 저작·재생하기 | [`zukbox`](https://github.com/zukuapp/zukbox) · [`zukbox-runtime`](https://github.com/zukuapp/zukbox-runtime) · [`zukbox-player`](https://github.com/zukuapp/zukbox-player) · [`zukbox-lang`](https://github.com/zukuapp/zukbox-lang) — [저장소 지도와 형식 구분](../docs/repository-map.md#zukbox-저작재생) |
| 전체 저장소의 역할 찾기 | [공개 저장소 지도](../docs/repository-map.md) · [개발자 사이트의 저장소 목록](https://zukuapp.github.io/docs/#repositories) |
| 버그 수정이나 문서 개선 제안하기 | [기여 안내](../CONTRIBUTING.md) · [지원 안내](../SUPPORT.md) |

## 문서와 기여

- [공식 개발 문서](https://zukuapp.github.io/docs/) · [GitHub 문서 목차](../docs/README.md) — 입문, 저장소 지도, 공개 아키텍처, 브랜드 원칙
- [기여 안내](../CONTRIBUTING.md) — 변경 제안과 검증 결과 작성
- [보안 정책](../SECURITY.md) — 취약점 비공개 신고
- [지원 안내](../SUPPORT.md) — 기술·서비스 문의 경로

<p align="center">
  <a href="https://trecillo.crevision.kr">Trecillo</a> ·
  <a href="https://github.com/zukuapp">GitHub</a> ·
  <a href="https://zuku.kr">ZUKU</a> ·
  <a href="mailto:contact@crevision.kr">문의</a>
</p>
