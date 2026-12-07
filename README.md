# HCI Marker AR (AR.js + A-Frame) — 실행 가이드

설치 없이 Android Chrome에서 돌아가는 마커 기반 AR 앱입니다.
AR.js 마커 인식 엔진은 수업(p.23~42)에서 배운 **ARToolKit**(jsartoolkit5)입니다.

## 폴더 구성
```
index.html            앱 본체 (UI + AR 장면)
libs/                 aframe 1.6.0, aframe-extras 7.7.0, AR.js 3.4.8 (로컬 포함)
models/Fox.glb        애니메이션 3D 모델 (Survey/Walk/Run 클립 포함)
data/patt.hci         직접 만든 커스텀 마커 패턴 파일
data/marker-hci.png   ← 인쇄하거나 모니터에 띄울 커스텀 마커
data/patt.hiro, hiro.png   기본 Hiro 마커
data/camera_para.dat  카메라 파라미터
```

## 1. 휴대폰에서 실행하기 (GitHub Pages, 약 5분)
카메라는 **HTTPS**에서만 켜지기 때문에 무료 호스팅인 GitHub Pages를 씁니다.
1. github.com 로그인 → New repository (예: `hci-ar`, Public)
2. "uploading an existing file" 클릭 → 이 폴더 안의 파일과 폴더 전부 드래그 → Commit
3. Settings → Pages → Branch: `main` / `(root)` → Save
4. 1~2분 뒤 `https://<아이디>.github.io/hci-ar/` 주소 생성
5. Android **Chrome**으로 접속 → 카메라 권한 허용

## 2. 마커 준비
- `data/marker-hci.png` 와 `data/hiro.png` 를 A4에 인쇄하거나 노트북 화면에 띄우기
- 흰 여백이 잘리지 않게, 반사 없는 곳에서

## 3. 기능
| 마커 | 증강 오브젝트 | 상호작용 |
|---|---|---|
| HCI (커스텀) | 여우 3D 모델 (glTF) | 둘러보기/걷기/달리기 애니메이션 전환, 회전, 크기 3단계 |
| Hiro (기본) | 토러스 매듭 + 링 | 회전·상하 이동·링 맥동 반복 애니메이션 |
상단 배지: 마커 인식 시 초록색 ✓

## 4. 결과 영상 촬영 팁
- Android 빠른 설정의 **화면 녹화**로 앱 화면을 녹화하고, 다른 폰으로 손+화면 함께 찍은 영상을 섞으면 좋습니다
- 추천 순서: 마커 인식 → 둘러보기 → 걷기 → 달리기 → 회전 → 크기 → Hiro 마커 함께 비추기 → 마커 가렸다 다시 보여주기(분실/재인식)

## 5. 마커를 또 바꾸고 싶다면
AR.js Marker Training 도구(https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/generator.html)에
이미지를 올리면 `.patt` 와 인쇄용 PNG가 나옵니다 → `data/`에 넣고 index.html의 `url="data/patt.hci"`만 바꾸면 됩니다.

## 6. PC에서 미리 보기
폴더에서 `python -m http.server 8000` → 웹캠 있는 PC에서 `http://localhost:8000` (localhost는 HTTP여도 카메라 허용)

## 크레딧
Fox 모델: CC-BY 4.0, PixelMannen(모델), @tomkranis(리깅/애니메이션), @AsoboStudio·@scurest(glTF 변환) — KhronosGroup glTF-Sample-Assets
