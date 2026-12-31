# openwrt-pqc

무선 네트워크(IEEE 802.11) 환경의 **양자내성암호(PQC) 프로토콜을 적용한 OpenWrt 펌웨어**입니다.
[OpenWrt](https://openwrt.org) 25.12를 기반으로, 제안·명세화한 PQC 프로토콜을 실제 기기에서
동작하는 펌웨어로 빌드합니다. 빌드 과정에서 [`hostap-pqc`](https://github.com/80211-pqc/hostap-pqc)와
[`liboqs-80211`](https://github.com/80211-pqc/liboqs-80211)을 패키지로 가져와 통합합니다.


## 목차

- [프로젝트 소개](#프로젝트-소개)
- [프로젝트 구성](#프로젝트-구성)
- [상태](#상태)
- [기반 (Upstream)](#기반-upstream)
- [빌드 & 설치](#빌드--설치)
- [PQC 옵션 동작 방식](#pqc-옵션-동작-방식)
- [릴리스](#릴리스)
- [라이선스](#라이선스)
- [기여 및 보안](#기여-및-보안)

## 프로젝트 소개

`openwrt-pqc`는 80211-PQC 프로젝트에서 제안·구현한 PQC 프로토콜을 실제 무선 공유기
펌웨어에 통합하는 레포입니다.

- 컴파일 옵션과 프로토콜 선택 UI(menuconfig)를 통해 PQC 프로토콜을 선택할 수 있습니다.
- `hostap-pqc`(hostapd/wpa_supplicant)와 `liboqs-80211`(PQC 연산)을 패키지로 끌어와 빌드합니다.
- 테스트가 완료된 펌웨어는 [릴리스](#릴리스)에 기록됩니다.

## 프로젝트 구성

80211-PQC 프로젝트는 다음 4개 레포로 구성됩니다.

| 레포 | 역할 |
|------|------|
| [protocol](https://github.com/80211-pqc/protocol) | 제안 및 표준 기반 상세 구현 명세 |
| [hostap-pqc](https://github.com/80211-pqc/hostap-pqc) | 프로토콜 실 구현체 |
| **openwrt-pqc** ✅ | 구현된 프로토콜을 적용한 펌웨어 |
| [liboqs-80211](https://github.com/80211-pqc/liboqs-80211) | 802.11 환경에 맞게 최적화된 liboqs 연산 구현체 |

## 상태

> ⚠️ **실험적 / 연구용 (Experimental)**
> 본 프로젝트는 연구 및 표준 제안을 목적으로 하는 실험적 구현입니다.
> 프로덕션 환경에서 사용하지 마십시오. 인터페이스와 프로토콜은 예고 없이 변경될 수 있습니다.

## 기반 (Upstream)

- **원본 프로젝트:** OpenWrt 25.12 — <https://openwrt.org>
- **원본 라이선스:** GPL-2.0-only (레포 내 `COPYING` 참조)
- 80211-PQC의 수정본은 OpenWrt 25.12를 기준으로 합니다.

## 빌드 & 설치

> ⚠️ 펌웨어를 기기에 설치(flashing)하는 과정은 잘못하면 기기가 부팅되지 않을 수 있습니다(bricking).
> 반드시 **대상 기기에 맞는 이미지**를 사용하고, 복구 방법을 미리 확인해 주세요.
> 지원기기에 대한 문서는 OpenWrt의 [하드웨어 지원 목록](https://openwrt.org/toh/start)을 참고하십시오.


### 1. 사전 준비

- OpenWrt 빌드가 가능한 Linux 환경 (빌드 의존성은
  [OpenWrt 빌드 문서](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem) 참고)

### 2. 소스 가져오기

```bash
git clone https://github.com/80211-pqc/openwrt-pqc.git
cd openwrt-pqc
./scripts/feeds update -a
./scripts/feeds install -a
```

> ℹ️ 빌드 시 `hostap-pqc`와 `liboqs-80211`은 패키지 정의에 따라 원격 레포에서 자동으로
> 받아옵니다. 별도로 clone할 필요가 없습니다.

### 3. 설정 (menuconfig)

```bash
make menuconfig
```

- 대상 기기에 맞는 **Target System / Subtarget / Profile**을 선택합니다. (iptime AX3000SE)
- WPA3-PQC 프로토콜을 사용하려면 다음 패키지를 선택합니다.
  ```
  Network  --->  <*> wpad-pqc-openssl
                 (IEEE 802.1x Auth/Supplicant, OpenSSL WPA3-SAE and PQC)
  ```

### 4. 빌드

```bash
make -j$(nproc)
```

- 빌드가 끝나면 펌웨어 이미지는 `bin/targets/<target>/<subtarget>/` 아래에 생성됩니다.

> ℹ️ 레포에 포함된 `build_hostapd.sh` 스크립트로 hostapd 관련 부분 빌드를 자동화할 수 있습니다.

### 5. 설치 (flashing)

- 생성된 sysupgrade 이미지를 대상 기기에 설치합니다. (LuCI 웹 UI 또는 `sysupgrade` 사용)
- 대상 기기·복구 방법은 해당 기기의 OpenWrt 문서를 확인해 주세요.

## PQC 옵션 동작 방식

`wpad-pqc-openssl` 패키지를 선택하면, hostapd 패키지의 Makefile이 PQC 전용 빌드
옵션(`CONFIG_PQC` 등)을 주입하고, `liboqs-80211`에서 빌드된 라이브러리를 링크하여
컴파일합니다.

- 활성화되는 주요 기능: PQC 프로토콜 지원, 관련 보안 옵션(802.11w, GCMP 등), liboqs 링크
- 구체적인 빌드 옵션과 주입 방식은 아래 파일에서 확인할 수 있습니다.
  - `package/network/services/hostapd/Makefile`

무선 설정(`/etc/config/wireless`)에서는 `wifi-iface`의 `encryption` 값을 `sae-pqc-512` 또는
`sae-pqc-768`로 지정합니다. AP와 STA에 같은 값을 사용하며, 암호 스위트와 802.11w는 프로파일에 맞춰
자동으로 정해집니다.

> ℹ️ 빌드 옵션은 개발 진행에 따라 변경될 수 있습니다. 최신 내용은 항상 위 파일을 직접 확인해 주세요.

## 릴리스

- 각 프로토콜에 대해 빌드·테스트가 완료된 펌웨어는 이 레포의 **Releases**에 기록됩니다.
- 릴리스에는 대상 기기와 적용된 프로토콜 정보를 함께 명시합니다.

## 라이선스

`openwrt-pqc`는 원본 OpenWrt와 동일하게 **GPL-2.0-only**로 배포됩니다.

- 원본 라이선스 전문은 레포 내 `COPYING`을 참조하십시오. (수정하거나 삭제하지 마십시오.)
- 수정한 파일에는 GPL-2.0 §2(a)에 따라 수정 사실을 표시합니다.
  ```makefile
  # SPDX-License-Identifier: GPL-2.0-only
  # Modified by 80211-PQC, 2026
  ```
- `hostap-pqc`(BSD-3-Clause)와 `liboqs-80211`(MIT 등)은 각자의 라이선스를 따르며,
  빌드 시 패키지로 통합될 뿐 본 레포의 라이선스와 별개입니다.

## 기여 및 보안

- **기여:** Fork & Pull Request 방식으로 받습니다. 본 레포에 기여한 코드는 **GPL-2.0-only**로
  배포됩니다. 모든 커밋에 `Signed-off-by`(DCO) 서명이 필요합니다.
  - OpenWrt 본체 자체의 개선은 원본 프로젝트 [OpenWrt](https://openwrt.org)에 제안해 주십시오.
  - PQC 통합·빌드 설정 관련 변경은 이 레포로 제출해 주십시오.
- **보안:** 취약점은 **공개 이슈로 등록하지 마십시오.** 제보 절차는
  [`SECURITY.md`](./SECURITY.md)를 참조하십시오.