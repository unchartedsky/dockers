---
title: "Alpine apk 정확 핀(=…-rN)은 스케줄 재빌드를 깨뜨린다 — 하한 핀(>=)을 쓴다"
module: mailbackup
date: 2026-12-17
problem_type: build_error
component: infrastructure
severity: medium
symptoms:
  - "`apk add` 실패 — `breaks: world[sqlite=3.49.2-r1]`"
  - "매일 03:30 UTC mailbackup 스케줄 빌드 실패"
root_cause: config_error
resolution_type: config_change
category: build-errors
framework_version: "alpine 3.22"
tags:
  - alpine
  - apk
  - docker
  - version-pinning
  - scheduled-builds
  - mailbackup
---

# Alpine apk 정확 핀(=…-rN)은 스케줄 재빌드를 깨뜨린다

## Problem

mailbackup 이미지의 매일 스케줄 빌드가 `apk add` 단계에서 실패했다. Dockerfile이 `sqlite=3.49.2-r1`을 정확 핀하고 있었는데, Alpine이 sqlite를 `3.49.2-r2`로 리빌드하면서 `-r1`을 저장소 인덱스에서 내렸기 때문이다.

## Symptoms

- `apk add` 실패: `breaks: world[sqlite=3.49.2-r1]`
- `.github/workflows/mailbackup.yml`의 매일 03:30 UTC 스케줄 잡이 빨간불

## What Didn't Work

- "리비전 없는 `=X.Y.Z`는 어떤 현재 리비전이든 매칭할 것"이라는 첫 가설 — 실측으로 기각됐다. 원격 docker 호스트에서 `apk add sqlite=3.49.2`도 `breaks: world[sqlite=3.49.2]`로 실패했다. apk의 `=` 제약은 빌드 리비전까지 정확 일치이고, 리비전을 생략하면 `-r0`으로 취급된다. `>=3.49.2`만 통과했다.
- 핀을 `sqlite=3.49.2-r2`로 갱신하는 최소 수정 — 동작하지만 다음 upstream 리빌드에 같은 방식으로 재발한다. 하한 완화를 선택한 이유는 이 절충 때문이다.

## Solution

`mailbackup/Dockerfile`의 apk 핀을 따옴표 친 하한 제약으로 바꿨다.

```dockerfile
# 이전
RUN apk add --no-cache isync=1.5.1-r0 restic=0.18.0-r7 sqlite=3.49.2-r1 bash curl tzdata ca-certificates \
 && curl -fsSL -o /tmp/hm.tgz https://github.com/pimalaya/himalaya/releases/download/v2.2.1/himalaya.x86_64-linux.tgz \
 && tar -xzC /usr/local/bin -f /tmp/hm.tgz himalaya \
 && rm /tmp/hm.tgz

# 이후
RUN apk add --no-cache "isync>=1.5.1" "restic>=0.18.0" "sqlite>=3.49.2" bash curl tzdata ca-certificates \
 && curl -fsSL -o /tmp/hm.tgz https://github.com/pimalaya/himalaya/releases/download/v2.2.1/himalaya.x86_64-linux.tgz \
 && tar -xzC /usr/local/bin -f /tmp/hm.tgz himalaya \
 && rm /tmp/hm.tgz
```

`>`는 따옴표 없이 쓰면 셸 리다이렉트가 되므로 하한 제약에는 항상 따옴표가 필요하다.

## Why This Works

- Alpine stable 브랜치 인덱스에는 각 패키지의 현재 빌드만 올라간다. 리빌드(`-rN` +1)가 일어나면 옛 빌드는 인덱스에서 내려가고, apk의 정확 핀(`=`)은 빌드 리비전까지 정확 일치라 반드시 해결에 실패한다.
- 하한 핀(`>=`)은 리빌드를 흡수한다. 이 저장소의 스케줄 재빌드는 업데이트 흡수가 목적이므로(tedicross 이미지가 `apt-get upgrade`로 fixable CVE를 흡수하도록 한 결정과 같은 방향) 의도와 맞물린다.
- 바이트 단위 재현성이 필요한 이미지는 정확 핀 + 수동 갱신이 맞다. 이 절충은 이미지 소비 방식에 따라 판단하는 문제다.

## Prevention

- 새 apk 핀을 추가할 때는 따옴표 친 하한 제약(`"pkg>=X.Y.Z"`)으로 쓴다.
- 다른 사이트 점검 결과: apt 계열 Dockerfile은 버전 핀이 없고, slackdump의 `apk add`도 핀이 없어 현재 트리에 위험 사이트는 더 없다.
- himalaya v2.2.1 바이너리 핀은 GitHub 릴리스 URL을 직접 받는 방식이라 이 리스크와 무관하다.
- 추천 체크(미작성 — 저장소에 린트·테스트 설정이 없어 새 도구 도입이 필요): CI에서 `grep -nE 'apk add[^&]*=[0-9]' */Dockerfile*` 같은 게이트로 정확 핀 재유입을 잡는다.
