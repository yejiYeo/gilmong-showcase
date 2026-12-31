<p align="right"><a href="README.md">English</a> | <b>한국어</b></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="길몽 앱 아이콘" />
</p>

<h1 align="center">길몽 (Gilmong)</h1>

<p align="center">
  <b>가입 없이 길몽 속을 거닐고, ASMR을 들으며 잠드는 웹 서비스</b>
</p>

<p align="center">
  <a href="https://hello-gilmong.pages.dev"><b>▶ 길몽 열기</b></a> ·
  <a href="https://yejiyeo.github.io/gilmong-showcase/assets/guide-ko.mp4"><b>사용 가이드 영상</b></a>
</p>

<p align="center">
  <a href="https://yejiyeo.github.io/gilmong-showcase/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="길몽 사용 가이드 영상 보기" /></a>
</p>

---

## 한눈에 보기

| | |
|---|---|
| **기간** | 2026.12.30 시작, 계속 개선 중 (1인 개발) |
| **형태** | 개인 포트폴리오 프로젝트 · 기획 · 설계 · 개발 · 배포 전부 |
| **플랫폼** | 웹 앱(PWA) · PC와 모바일 브라우저 |
| **스택** | TypeScript · Vite · Canvas 2D · WebSocket · Cloudflare Pages / Workers / Durable Objects · Service Worker |
| **소스 코드** | 비공개 저장소입니다. 요청하시면 리뷰용으로 열람 권한을 드립니다. |

## 무엇을 만들었나

한국에서는 똥 꿈을 꾸면 돈이 들어오고, 돼지꿈을 꾸면 재물이 굴러온다고 합니다.
길몽은 그런 **좋은 꿈속을 직접 돌아다니다가, 소리를 켜고 그대로 잠드는** 서비스입니다. 가입도 채팅도 없습니다.

| <img src="assets/poop-field.png" width="150" alt="똥밭에서 구르기"/> | <img src="assets/pig-pen.png" width="150" alt="돼지 우리에서 함께 쉬기"/> | <img src="assets/great-handshake.png" width="150" alt="세종대왕과 악수"/> | <img src="assets/selfie.png" width="150" alt="함께 찍은 셀카"/> | <img src="assets/river.png" width="150" alt="황금 강의 물고기"/> | <img src="assets/asmr.png" width="150" alt="ASMR 듣기"/> |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 똥밭 | 돼지 우리 | 숨은 위인 | 셀카 | 황금 강 | ASMR 듣기 |

<sub>실제 서비스 화면입니다. 함께 보이는 접속자는 촬영용으로 접속한 것입니다.</sub>

## 주요 기능

| 기능 | 설명 |
|---|---|
| **지역마다 다른 꿈** | 한국에서는 똥밭, 돼지우리, 황금 강이 열리고, 그 밖의 나라에서는 황금 강이 열립니다. 설정에서 지역을 직접 고를 수도 있습니다. |
| **함께 있는 사람** | 같은 공간의 접속자가 실시간으로 보입니다. 한 공간에 최대 50명, 돼지 우리에는 최대 10명이 모입니다. |
| **변신과 놀이** | 똥, 돼지, 황금 물고기로 변신하고, 구르고, 쓰다듬고, 낚시합니다. |
| **숨은 위인** | 덤불에서 나라별 위인을 찾으면 악수하고 업어 보고 셀카를 찍습니다. 한국은 세종대왕, 신사임당, 이순신 장군이고, 해외는 미국, 일본, 영국 지폐의 인물 7명입니다. |
| **ASMR 듣기** | 15분이나 30분 뒤 소리가 저절로 꺼집니다. |

## 신경 쓴 부분

- **저장하지 않는 서버** — 데이터베이스가 없습니다. 서버는 지금 연결된 사람의 잠옷 색, 위치, 동작만 전달하고 연결이 끊기면 버립니다.
- **가벼운 3D** — 관절이 있는 3D 모델을 개발 PC에서 미리 렌더링하고, 앱은 결과 이미지만 받아 Canvas 2D로 합성합니다. 휴대폰에서 3D 엔진을 돌리지 않습니다.
- **키보드만으로 끝까지** — 캔버스 속 물건에 투명한 버튼을 겹쳐 Tab과 방향키로 고를 수 있습니다. WCAG 2.2 A·AA 자동 검사(axe-core)를 통과했고, 실제 화면 낭독기로는 아직 확인하지 않았습니다.
- **부하 시험** — 개발 PC에서 300명이 동시에 들어와 움직여도 빠진 메시지가 없었습니다. 실제 주소에서는 30명까지 확인했습니다.
- **서버가 막혀도 열리는 화면** — 화면은 CDN의 정적 파일이라, 실시간 서버의 한도를 넘겨도 혼자서는 계속 놀 수 있습니다.

## 구조

```mermaid
flowchart LR
  U[브라우저<br/>Canvas 2D · Service Worker] -->|화면, 그림, 소리| C[Cloudflare Pages CDN]
  U -->|접속 국가| W[Worker]
  U <-->|WebSocket<br/>위치, 동작, 잠옷 색| D[Durable Object<br/>공간 하나에 하나]
```

## 이용해 보기

- **웹:** https://hello-gilmong.pages.dev — 가입 없이 바로 들어갑니다. 한국어와 영어를 지원합니다.
- **소스 코드 열람:** 필요하시면 연락 주세요.

## 소리 출처

영상의 파도 소리는 cristiano.bocci의 [Waves of the Tyrrhenian sea, Baratti](https://archive.org/details/aporee_45886_52115), 돼지 소리는 Simon Opit의 [Croft Pigs](https://archive.org/details/aporee_67198_77736)입니다. 둘 다 퍼블릭 도메인입니다.

## 연락

Yeji Yeo · yejiyeo@gmail.com
