# [프로젝트명] — 웹게임(2D) 기반 그래픽 실습

> 컴퓨터그래픽스(2) | 2026학년도 2학기 | 담당교수: 최도현
> 작성자: (학번) / (이름)
> 최종 수정일: (YYYY-MM-DD)

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [개발 환경](#2-개발-환경)
3. [x 주차 별 세부 내용]
4. [실행 방법](#5-실행-방법)
5. [트러블슈팅 기록](#6-트러블슈팅-기록)
6. [참고 자료](#7-참고-자료)

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트명 | (예: Survivor 2D) |
| 장르 | 2D 탑뷰 서바이벌 액션 (Vampire Survivors 스타일) |
| 플랫폼 | Web (WebGL2) |
| 조작 | WASD / 방향키 이동, 자동 공격 |
| 한 줄 소개 | (자신의 게임을 한 문장으로 설명) |

---

## 2. 개발 환경

| 항목 | 값 |
|---|---|
| Unity 버전 | 6000.5.1f1 |
| Render Pipeline | Universal RP (2D Renderer) |
| Input System | New Input System (Input System Package) |
| UI | TextMesh Pro |
| 웹 빌드 | WebGL 2 (WebGPU 실험적 지원 별도) |

---

## 3. 2주차 — 프로젝트 준비 & 웹 빌드

### 3.1 프로젝트 초기 세팅

- [ ] Unity 6000.5.1f1로 2D URP 템플릿 프로젝트 생성
- [ ] `2주차_StarterProject.unitypackage` 임포트
- [ ] `CG2 Starter → Step 1 → Step 2 → Step 3` 순서로 씬 빌드
- [ ] ▶ Play 버튼으로 정상 동작 확인 (WASD 이동, 자동 공격, 적 스폰)

### 3.2 씬 구성 요약

```
Player      SpriteRenderer(Order 2) · Rigidbody2D · CircleCollider2D
            PlayerController · HitReceiver · Health · WeaponController

Enemy       SpriteRenderer(Order 1) · Rigidbody2D · CircleCollider2D
            EnemyAI · HitReceiver · Health

Projectile  SpriteRenderer(Order 3) · Rigidbody2D · CircleCollider2D(Trigger)
            Projectile

Canvas      Screen Space - Overlay · HUD(Script)
            HpBar / ExpBar / ScoreText / LevelText / TimeText / GameOverPanel
```

### 3.3 웹 빌드 확인

- [ ] `File → Build Profiles → Web → Build And Run`으로 브라우저 실행 확인
- [ ] 빌드 소요 시간: 약 ( )분
- [ ] 브라우저 정상 실행 여부: (예/아니오)

**웹 빌드 vs 에디터 Play 차이**

| 항목 | 에디터 Play | 웹 빌드 |
|---|---|---|
| 실행 속도 | 즉시 | 1~3분 |
| 확인 목적 | 로직 테스트 | 실제 브라우저 동작 확인 |

### 3.4 GitHub 업로드 체크리스트

- [ ] `.gitignore`에 `Library/`, `Temp/`, `Obj/`, `Build/`, `Logs/`, `UserSettings/` 포함 확인
- [ ] `Assets/`, `ProjectSettings/`, `Packages/`는 반드시 포함
- [ ] 개별 파일 100MB 초과 여부 확인 (대용량은 Git LFS 고려)

## 4. 실행 방법

### 에디터에서 실행

```
1. Unity 6000.5.1f1로 프로젝트 열기
2. Assets/StarterProject/Scenes/SampleScene 열기
3. ▶ Play 버튼 클릭
```

### 웹 빌드 실행

```
1. File → Build Profiles → Web 선택
2. Build And Run 클릭
3. 브라우저에서 자동 실행 확인
```

---

## 5. 트러블슈팅 기록

> 진행 중 겪은 문제와 해결 과정을 기록하세요 (선택 사항이지만 권장).

| 문제 | 원인 | 해결 방법 |
|---|---|---|
| (예: unitypackage 임포트 실패) | (예: 압축 구조 불일치) | (예: 개별 스크립트 수동 교체) |
| | | |

---

## 6. 참고 자료
- 수업 자료: 2주차 PPT



## 3주차 간단 문제






![alt text](image.png)


![alt text](image-1.png)


![alt text](image-2.png)



Q & A


• 오늘의 핵심 정리


• 오브젝트 수와 Draw Call 수는 항상 같은 값이 아니다.


• SRP Batcher는 Draw Call을 감소 x, CPU 렌더링 준비 비용을 줄이는 기
술이다.


• Sprite Atlas는 텍스처를 통합해 배칭 조건을 개선할 수 있지만, 메모리
증가와 같은 대가가 발생한다.


• SRP Batcher에 Sprite Atlas의 조합은 실제 성능 테스트를 통해 검증해
야 한다.


## 4주차 간단 문제



![alt text](4주차%29%231.png)


![alt text](4주차%29%232.png)


![alt text](4주차%29%236.png)


![alt text](4주차%29기록표.png)


4주차 추가 분석


기존 텍스처 4종에 아틀라스를 적용한다.
STATS 확인 및 기존 Mixed와 성능 차이는?


#3에서 Tris는 그대로인데 DrawCalls만 2 → 5로 늘었습니다. 이는 그리는 양이 아니라 타일이 참조하는 텍스처가 4종으로 나뉘어 배칭이 끊긴 것이 원인입니다. 아틀라스를 적용하면 바닥·벽·장식·위험 4장이 한 장의 텍스처로 합쳐집니다. 그 결과 청크 안의 타일들이 다시 같은 텍스처를 참조하게 되어 하나로 묶이고, DrawCalls가 Single(#1)과 비슷한 수준으로 돌아옵니다. 컬링 범위는 바뀌지 않으므로 Tris는 8,192 그대로입니다.

정리하면 Sprite Atlas는 삼각형 수가 아니라 텍스처 전환으로 인한 Draw Call 증가를 해결합니다. 3주차의 Atlas 실험(DrawCalls 38 → 2)과 같은 원리가 타일맵에도 적용된다는 것을 확인할 수 있습니다.

※ 위 수치는 예상값입니다. 제출할 때는 실제 Stats에서 측정한 값으로 채워 주세요. FPS는 DrawCalls가 줄어든 만큼 Mixed보다 같거나 약간 높게 나올 가능성이 큽니다.



4주차 핵심 정리


• Tilemap Renderer(Chunk)는 드로우 콜(Draw Call)을 최적화하는 기법
이다.


• 정렬이 필요없는 바닥과 벽은 Chunk 모드를 사용하고, 캐릭터와의 정
렬이 중요한 오브젝트만 Individual 모드로 분리한다.


• 병목의 최우선 과제는 드로우 콜 및 SetPass Call 병목을 개선하는 것이
다.


## 5주차 간단문제


![alt text](<5주차 실습1.png>)

![alt text](5주차실습2.png)

![alt text](5주차_표.png)



5주차 추가 분석


카메라 최적화: Size 값은 화면 렌더링 범위를 결정하며, 타일맵은 청크 단위로 컬링되어 시야 이동 시 Tris 수치가 계단형으로 변합니다.

UI Canvas 구성: 정적인 요소와 동적인 요소를 분리하면 UI 변경 시 발생하는 CPU의 메시 재구성 비용을 크게 줄일 수 있습니다.

에셋 가공 및 적용: AI 생성 원본은 불필요한 배경이나 워터마크를 정리하고, 프로젝트 규격(PPU 64, 알파 채널 등)에 맞게 텍스처를 가공해야 합니다.

최적화 성능 결과: PPU 규격과 아틀라스 설정만 통일하면 에셋 디테일이 변경되어도 렌더링 비용(드로우콜, GPU 메모리)은 늘어나지 않습니다. (동일 조건 반복 측정 필수)


5주차 핵심 정리

• 카메라 : Orthographic Camera의 Size는 화면에 보이는 World Unit을 결정하고, Tilemap은 Chu
nk 단위로 컬링되어 Tris가 조금씩 변한다.

• UI : Canvas 분리는 GPU 드로우콜과 CPU 재구성 범위 사이의 선택이다.

• 에셋 : AI 이미지는 원본 점검(배경 · 워터마크 · 바닥) → 가공(PPU 64 · 알파 정리) → 프로젝트
규격에 맞는 텍스텨 설정을 거쳐야 쓸 수 있다.

• 성능 : 규격을 맞춘 에셋 교체는 DrawCalls · GPU 메모리를 바꾸지 않는다. 비교는 같은 환경 안
에서, 같은 구간을, 여러 번 측정해야 한다.


## 6주차 간단 문제

[6주차 핵심 3줄] 

빛과 조명을 의도대로 계산하기 위해 프로젝트 초기에 색 공간(Linear)을 확정해야 합니다.

주조·보조·강조색을 비율에 맞게 설정하고, UI 버튼은 흰색 원본에 Color Tint를 적용해 상태를 표현합니다.

색상 변경 방식(MPB 등)에 따른 렌더링 비용을 실측하고, 조명을 분리하여 캐릭터 가독성을 높입니다.

[아트가이드] Assets/CG2Week6/ArtGuide/ArtGuide.md

[팔레트] ![alt text](<6주차 palette_swatch.png>)

[측정기록표] ![alt text](<6주차 기록표.png>)

[색변화] ![alt text](<6주차 색변화1.png>) ![alt text](<6주차 색변화2.png>)

[흑백사진] ![alt text](<6주차 흑백사진.png>)

[테마비교] ![alt text](<6주차) 5주차와 테마비교.png>)


## 7주차 간단 문제

[7주차 핵심 3줄 요약]

노멀 맵은 색상이 아닌 '방향' 정보이므로 텍스처 설정 시 반드시 sRGB를 OFF해야 합니다.

노멀 맵 생성 시 캐릭터는 '혼합', 타일은 '밝기' 방식을 쓰며, _NormalMap 이름으로 오타 없이 연결해야 합니다.

방향성 조명(Spot Light 2D)을 추가하고 Normal Maps 옵션을 Accurate로 켜야 입체감이 나타납니다.

[#측정1] ![7주차 실습 측정 1](<7주차 실습1.png>)

[#측정2] ![7주차 실습 측정 2](<7주차 실습2.png>)

[#측정3] ![7주차 실습 측정 3](<7주차 실습3.png>)

[추가 캡처] ![좌우 측정 실습](measure1_lab_left_right.png) ![AI 적 슬라임 구현](method_ai_enemy_slime.png) ![노멀 맵 적용 전후](week7_normalmap_before_after.png)

[조명 실습 영상] <video controls src="7주차실습 영상.mp4" title="2D 방향성 조명 실습"></video>


## 8주차 간단 문제

[8주차 핵심 3줄 요약]

그림은 밝게 칠하고 환경광은 0.06으로 낮춰서 명암 폭을 8에서 128로 넓혔다.

Shadow Caster 2D의 Casting Source를 CompositeCollider2D로 바꿔 그림자를 만들었다 (그늘 면적 6.6%).

그림자 조명은 비싸서(SetPass +20) 랜턴과 횃불에만 켰다.

[#측정1] ![alt text](8주차_측정1.png)

[#측정3] ![alt text](8주차_측정3.png)

[#측정4] ![alt text](8주차_측정4.png)

[#측정6] ![alt text](8주차_측정6.png)

[그림week8_before_after.png] ![alt text](week8_before_after.png)

[8주차실습영상] ![alt text](8주차_영상.gif)


## 10주차 간단 문제

[10주차 핵심 3줄 요약]

SpriteRenderer.color는 곱하는 색이라 흰색을 곱해도 그림이 하얘지지 않아서(바뀐 픽셀 0.0%), Shader Graph로 Lerp(원래 색, 흰색, _FlashAmount) 셰이더를 만들었다.

Sprite Lit 셰이더는 조명을 받아 어두운 곳에서는 플래시가 회색(96)이라, FlashColor를 HDR Intensity 2로 올려 어디서든 하얗게(255) 보이게 했다.

맞은 적만 번쩍이도록 머티리얼 복사본(.material)에 숫자 하나만 넣고, OnDestroy에서 지우고 unscaledDeltaTime으로 돌렸다(바뀐 픽셀 96.4%, 비용은 공유 머티리얼과 같음).

[#측정1] ![alt text](10주차_측정1.png)

[#측정3] ![alt text](10주차_측정3.png)

[#측정5] ![alt text](10주차_측정5.png)

[#측정6] ![alt text](10주차_측정6.png)

[#전후그림] ![alt text](10주차_전그림.png)  ![alt text](10주차_후그림.png)

[ShaderGraph창] ![alt text](10주차_ShaderGraph.png)

[Gif] ![alt text](10주차_영상.gif)

## 11주차 간단 문제

![alt text](week11_death_frames.png) ![alt text](week11_dissolve_steps.png) ![alt text](week11_edge_moves.png)
![alt text](image-3.png)

## 12주차는 결석으로 실습 못했습니다!

## 기말보고서
# 문제1. 변경점 표(7-12주차)
7~12주차에 넣은 다섯 가지 기능 중 비용이 큰 것은 **8주차 그림자 조명**(1개당 SetPass +20)과 **7주차 노멀 맵**(+7.9 MB · DrawCalls +10)이다. 나머지 셋은 비용이 거의 없거나 순간적이다. 참고값은 수업 시간의 에디터 측정만 옮겼다.

| 주차 | 넣은 것 | 수업의 에디터 측정 (참고값) | 내가 바꾼 값 · 이유 |
|:---:|---|---|---|
| 7 | 노멀 맵 | 입체감 0 → 23.6<br>렌더 텍스처 +3개 · +7.9 MB (#3) | **Normal Maps Quality Accurate · Distance 1 유지.**<br>Disabled에서는 빛 방향과 상관없이 입체감이 0.0이었고, Accurate에서 23.6으로 올라 효과가 분명했다. Fast와 Accurate는 DrawCalls · 메모리가 같아서(31 · 142.3 MB) 비용 차이가 없다. 대신 노멀 버퍼 +7.9 MB가 고정으로 들어가서, 문제 2 조건 Ⓒ에서 끌 두 번째 후보로 둔다. |
| 8 | 2D 조명 · 그림자 | 그림자 조명 1개 =<br>DrawCalls +8 · SetPass +20 · +3.95 MB (#6) | **그림자 조명 4개 유지(횃불 · 가로등 2 · 랜턴).**<br>그림자를 켜자 명암 폭이 8에서 128로, 그늘 면적이 0%에서 6.6%로 늘었다. 하지만 그림자 조명 하나가 일반 조명보다 DrawCalls 4배, SetPass 10배라서 에디터 비용이 가장 크다. 그래서 문제 2 조건 Ⓑ에서 가장 먼저 끌 대상으로 정했다. 효과가 작은 가로등 2개부터 끈다. |
| 10 | 피격 플래시 | DrawCalls · SetPass 같음 (#4)<br>복사본은 개수만 는다 (#6) | **FlashColor HDR Intensity 2 · 머티리얼 복사본 방식 유지.**<br>Intensity 0의 흰색은 조명 밖에서 96(회색)이었는데, Intensity 2에서 세 자리 모두 255가 됐다. 값 넣는 방법은 MPB 대신 `.material` 복사본을 썼다. 복사본은 공유와 비용이 같았고(32 · 17 · SRP Batcher 23), MPB는 SRP Batcher 호출을 23에서 3으로 떨어뜨렸다. |
| 11 | 디졸브 소멸 | 복사본은 죽는 적만 (#5)<br>풀 장부 = 실제 (#6) | **Remap Out Min Max (0.10, 0.70) → (0.10, 0.80), EdgeColor HDR Intensity 3.**<br>측정 #2에서 내 노이즈는 0.8 근처까지 있었다. 그래서 0.70이면 진행도 1에서도 0.8%가 남았고, 0.80으로 바꾸니 0%가 되고 진행도 0.5에서 47%가 남았다. 경계 색은 조명 밖 빨강 값이 Intensity 0에서 79였는데 Intensity 3에서 198로 올라 어두운 곳에서도 보인다. |
| 12 | 마법진 · 폭발 · 꼬리 | 폭발 10개 2.97 ms<br>흔한 실수 GC 411 → 2640 B (#6) | **수업 정답 값 유지** (마법진 · FX_Explosion 세 층 · Trail Time 0.15).<br>폭발 10개가 60 fps 한 프레임의 18%를 쓰지만, 죽을 때만 생기는 순간 비용이라 상시 비용인 7 · 8주차보다 뒤에 둔다. 폭발 수를 늘리지 않고 `GetComponentsInChildren`을 매번 부르지 않아서 GC를 411 B 수준으로 유지했다. |

**문제 2에서 끌 순서.** 조건 Ⓑ는 8주차 그림자 조명이다. 상시 비용이 가장 크기 때문이다(그림자 조명 4개 기준 SetPass 약 +80). 조건 Ⓒ는 7주차 노멀 맵이다. 고정으로 +7.9 MB · DrawCalls +10이 들어간다. 10 · 11 · 12주차는 비용이 거의 없거나 순간적이라 세 조건 모두 켜 둔다.

# 문제 2
![alt text](<기말과 PROFILER그래프 캡처.png>)
![alt text](<웹 화면.png>)
![alt text](<기말과제 플레이.gif>)

## 기말보고서 문제 2. Web 빌드 측정

문제 1에서 정한 순서대로 비용이 큰 기능을 하나씩 끄고 Web 빌드에서 재는 것이 계획이었다. Unity Profiler가 Web 플레이어에 연결되지 않아서, 교수님 자료의 대안인 **Chrome Frame Rendering Stats**로 쟀다. 이번에는 **조건 Ⓐ(최종, 모두 켬) 1회**만 측정했다.

### 측정 조건

| 항목 | 값 |
|---|---|
| PC | Intel Core i7-13700 (2.10 GHz) · RAM 16 GB (4400 MT/s) · 그래픽 카드 8 GB (여러 GPU 설치) |
| 브라우저 | Chrome · Unity 기본 Web 템플릿 화면 크기 |
| 장면 | 게임 시작 후 약 30초 · 적 10마리 이상이 몰린 상태 |
| 빌드 | Web · Development Build |
| 측정 도구 | Chrome DevTools → Rendering → Frame Rendering Stats |

### 조건

| 조건 | 내용 |
|:---:|---|
| Ⓐ 최종 | 모두 켠 내 게임 (그림자 조명 4개 · 노멀 맵 Accurate · 피격 플래시 · 디졸브 · 폭발) |

### 측정값

| 조건 | Frame Rate | 프레임 시간 (= 1000 ÷ fps) | 끊김 (그래프) | GPU memory |
|:---:|---:|---:|:---:|---:|
| Ⓐ 최종 | 60.0 fps | 16.7 ms | 없음 (평평함) | 8.4 MB (최대 536.9 MB) |

Chrome 측정은 Profiler와 달리 GC Alloc을 볼 수 없다. GC는 12주차 에디터 측정(폭발 10개 GC 411 B)을 참고값으로 둔다.

![Web 측정 화면](images/final/web_chrome_A.png)

---

## 기말보고서 문제 3. 다섯 칸 분석

| 칸 | 내용 |
|---|---|
| **조건** | PC i7-13700 · RAM 16 GB · 그래픽 8 GB · Chrome · Unity 기본 Web 템플릿 화면 · 게임 시작 후 약 30초, 적 10마리 이상이 몰린 장면 · Development Build · Chrome Frame Rendering Stats |
| **원문** | Ⓐ 최종: 60.0 fps · GPU memory 8.4 MB (최대 536.9 MB) · 그래프 평평 |
| **지표 뜻** | **Frame Rate**: 1초에 그린 화면 수. 60 fps = 한 프레임 16.7 ms이고, 브라우저는 모니터 주사율(60 Hz)보다 빠르게 그리지 않으므로 60이 상한이다.<br>**그래프 모양**: 막대가 평평하면 끊김이 없고, 아래로 꺼지면 그 순간 프레임이 늦었다.<br>**GPU memory**: 브라우저가 이 게임에 쓰는 그래픽 메모리. 노멀 버퍼 · 그림자 텍스처가 여기에 들어간다. |
| **읽는 법** | 모두 켠 Ⓐ에서 적이 10마리 넘게 몰려도 **60 fps 상한에서 끊김 없이** 돌았다. 에디터에서는 그림자 조명 4개(SetPass 약 +80)와 노멀 맵(+7.9 MB · DrawCalls +10)이 가장 비쌌지만, Web에서는 이 비용을 더해도 한 프레임 16.7 ms 안에 들어왔다. 에디터 비용은 '어디가 비싼지' 방향을 알려 줬고, 이 PC의 Web 빌드에서는 아직 한계에 닿지 않았다. GPU memory 8.4 MB는 최대 536.9 MB의 약 1.6%다. |
| **핵심** | **최종 설정: Ⓐ (모두 켬) 유지.**<br>근거: 모두 켠 상태에서도 Web 빌드가 60 fps 상한에서 끊김 없이 돌고, GPU memory가 8.4 MB로 여유가 크다.<br>한계: 측정이 Ⓐ 1회뿐이라 조건 간 비교는 하지 못했다. 더 느린 PC에서 60 fps 아래로 떨어지면 문제 1의 순서대로 가로등 그림자 2개 → 그림자 전체 → 노멀 맵 순으로 끈다. |

에디터 숫자는 방향만 알려 줬고, 최종 결정은 위 Web 빌드 숫자로 했다.
