# 기여 가이드 (Contributing)

`openwrt-pqc`에 관심 가져주셔서 감사합니다. 이 문서는 기여 범위, 절차, 커밋 규칙을 안내합니다.
기여하기 전에 **[기여 범위](#기여-범위)** 를 먼저 확인해 주세요. 변경의 성격에 따라
제출해야 할 위치가 달라집니다.

> ℹ️ `openwrt-pqc`는 **GPL-2.0-only**로 배포됩니다. 이 레포에 기여한 코드도 동일한 라이선스로 배포됩니다.


## 목차

- [기여 범위](#기여-범위)
- [기여 유형](#기여-유형)
- [개발 환경 및 빌드](#개발-환경-및-빌드)
- [기여 절차](#기여-절차)
- [커밋 규칙](#커밋-규칙)
- [코드 스타일](#코드-스타일)
- [Pull Request 체크리스트](#pull-request-체크리스트)
- [리뷰 및 병합](#리뷰-및-병합)
- [원본 변경 받아오기](#원본-변경-받아오기)
- [라이선스 및 DCO](#라이선스-및-dco)

## 기여 범위

`openwrt-pqc`는 [OpenWrt](https://openwrt.org) 25.12의 포크이며, PQC 프로토콜을 펌웨어로
통합하는 레포입니다. 변경의 성격에 따라 제출 위치가 다르므로, 아래 표를 먼저 확인해 주세요.

| 변경 성격 | 제출 위치 |
|-----------|-----------|
| PQC 패키지 통합, 빌드 설정, 타겟 기기 지원·검증 | `openwrt-pqc` |
| PQC와 무관한 OpenWrt의 버그·기능 개선 | 원본 프로젝트 [OpenWrt](https://openwrt.org) |
| hostapd/wpa_supplicant의 PQC 구현 자체 | [hostap-pqc](https://github.com/80211-pqc/hostap-pqc) |
| PQC 연산·최적화 (liboqs) | [liboqs-80211](https://github.com/80211-pqc/liboqs-80211) |
| 프로토콜 설계·명세 관련 논의 | [protocol](https://github.com/80211-pqc/protocol) |

> ℹ️ OpenWrt 자체의 개선을 이 레포에 제출하면, 원본과의 병합이 어려워지고
> 유지보수 부담이 커집니다. 순수 OpenWrt 개선은 반드시 원본으로 보내주세요.

## 기여 유형

이 레포에서 환영하는 기여는 다음과 같습니다.

- **빌드 설정 개선** — PQC 패키지 통합, 컴파일 옵션, feed 구성 등
- **타겟 기기 지원** — 새로운 기기에서의 빌드·동작 검증
- **버그 수정** — 빌드 실패, 패키지 통합, 펌웨어 동작 관련 버그
- **문서 개선** — README, 본 가이드, 빌드 안내 등
- **보안 취약점 제보** — 아래 주의사항 참고

> ⚠️ **보안 취약점은 공개 이슈로 등록하지 마십시오.**
> 취약점은 비공개로 제보해야 합니다. 절차는 [`SECURITY.md`](./SECURITY.md)를 참고해 주세요.

## 개발 환경 및 빌드

- 빌드 방법은 [README](./README.md)의 **빌드 & 설치** 섹션을 참고해 주세요.
- 변경 사항은 다음을 확인한 뒤 제출해 주세요.
  - `make`로 **펌웨어 빌드가 통과**하는지
  - 가능하면 **실제 대상 기기에서 동작**하는지 (예: iptime AX3000SE)
- 빌드 옵션이나 패키지 정의를 바꾼 경우, 어떤 타겟에서 검증했는지 PR에 명시해 주세요.

## 기여 절차

이 프로젝트는 **Fork & Pull Request** 방식으로 기여를 받습니다.

1. 이 레포를 **Fork**합니다.
2. 작업용 브랜치를 만듭니다. (예: `feat/target-ax3000se`, `fix/hostapd-build`)
3. 변경 사항을 작업하고, **`Signed-off-by`를 포함하여** 커밋합니다. ([커밋 규칙](#커밋-규칙) 참고)
4. Fork한 레포에 push한 뒤, 이 레포로 **Pull Request**를 생성합니다.
5. 리뷰 의견에 따라 수정하고, 승인되면 병합됩니다.

> ℹ️ 큰 변경이나 새 타겟 지원처럼 검증이 필요한 작업은 PR 전에 Issue로 먼저 논의해 주세요.
> 방향을 맞춘 뒤 작업하면 재작업을 줄일 수 있습니다.

## 커밋 규칙

**Signed-off-by (DCO)**

- 모든 커밋에는 `Signed-off-by` 서명이 **필수**입니다.
- 커밋 시 `-s` 옵션을 사용하면 자동으로 추가됩니다.
  ```bash
  git commit -s -m "커밋 메시지"
  ```
- 이 서명은 [Developer Certificate of Origin](https://developercertificate.org/)에 동의함을
  의미합니다. 즉, 제출하는 코드를 해당 라이선스로 기여할 권리가 있음을 확인하는 것입니다.

**커밋 메시지**

- 제목은 간결하게, 본문에는 **무엇을 왜** 바꿨는지 적어주세요.
- 빌드·패키지 관련 변경은 어떤 타겟·옵션에 영향을 주는지 명시하면 리뷰에 도움이 됩니다.

**SPDX 헤더 및 수정 표시 (GPL-2.0)**

- 새로 작성한 파일에는 SPDX 헤더를 포함합니다.
  ```makefile
  # SPDX-License-Identifier: GPL-2.0-only
  ```
- 원본 OpenWrt 파일을 수정할 때는, GPL-2.0 §2(a)에 따라 **원본 저작권 라인을 유지**하고
  수정 사실을 표시합니다.
  ```makefile
  # SPDX-License-Identifier: GPL-2.0-only
  #
  # Copyright (C) ... OpenWrt.org
  # Modified by 80211-PQC, 2026
  ```
- **원본 저작권 라인이나 `COPYING`을 삭제하지 마십시오.**

## 코드 스타일

- OpenWrt의 패키지 작성 관례(Makefile 구조, feed 구성 등)를 따릅니다.
  주변 코드·패키지와 **일관성**을 유지해 주세요.
- OpenWrt 패키징 가이드는 [OpenWrt 개발 문서](https://openwrt.org/docs/guide-developer/start)를
  참고할 수 있습니다.
- 불필요한 포매팅 변경(공백·줄바꿈만 바꾸는 변경)은 리뷰를 어렵게 하므로 지양해 주세요.

## Pull Request 체크리스트

PR을 생성하기 전에 아래를 확인해 주세요.

- [ ] `make` 빌드가 통과
- [ ] (가능한 경우) 대상 기기에서 동작을 확인
- [ ] 검증한 타겟·빌드 옵션 PR에 명시
- [ ] 모든 커밋에 `Signed-off-by`가 포함
- [ ] 새로 추가한 파일에 SPDX 헤더 존재
- [ ] 수정한 원본 파일의 저작권 라인 유지, 수정 표시
- [ ] 필요한 경우 관련 문서를 업데이트

## 리뷰 및 병합

- 제출된 PR은 프로젝트 관리자의 리뷰를 거쳐 병합됩니다.
- 리뷰에서 수정 요청이 있을 수 있으며, 논의 후 반영합니다.

> ℹ️ 현재 별도의 관리자 조직이 구성되기 전까지는 프로젝트 오너가 리뷰를 담당합니다.

## 원본 변경 받아오기

원본 저장소의 이력이 연결되어 있어 `git merge`로 새 변경을 받을 수 있습니다.

```bash
git remote add upstream https://github.com/openwrt/openwrt.git
git fetch upstream openwrt-25.12
git switch -c sync/upstream origin/main
git merge upstream/openwrt-25.12
```

ipTIME AX3000SE를 지원하는 릴리스 브랜치인 `openwrt-25.12`를 따라갑니다. hostapd 패키지의 기준 hostap 커밋이
바뀌면 `hostap-pqc`도 같은 커밋으로 먼저 맞춥니다.

이 PR은 **Create a merge commit**으로 병합합니다. Squash나 Rebase로 병합하면 원본 이력과의 연결이 끊어집니다.

## 라이선스 및 DCO

- 이 레포에 기여한 코드는 프로젝트와 동일하게 **GPL-2.0-only**로 배포됩니다.
- 커밋에 `Signed-off-by`를 포함함으로써, 기여자는
  [DCO](https://developercertificate.org/)에 동의하는 것으로 간주됩니다.