**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 신경망 연구소 — 3D로 설명하는 AI

신경망 27종을 한 층씩 3D로 살펴보는 27층 건물입니다. 돌려 보고 값을 바꿔 보며 읽습니다.

- 사이트: https://adminmrobo.github.io/ai_in_3d/
- 글 · 안상선 ((주)M-Robo 대표)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 층 구성

27종과 묶음은 [신경망 구조 도감](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)을 따르고, 층은 쉬운 것부터 어려운 것 순으로 놓았습니다(1~9층 쉬움, 10~18층 보통, 19~27층 어려움).
경사하강법·학습률·배치·에포크처럼 "어떻게 배우는가"에 대한 내용은 로비와 [Fish Market 연구실](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2장·3장으로 안내합니다.
원본 차트: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 층 | 난이도 | 약어 | 이름 | 묶음 | 상태 |
|---|---|---|---|---|---|
| 로비 | - | - | AI 뒤에 있는 수학 ([`math_behind_ai/`](math_behind_ai/)) | 모든 층의 공통 기초 | 공개 |
| 1층 | 쉬움 | P | 퍼셉트론 | 기본 순방향 신경망 | [열기](floors/?f=1) |
| 2층 | 쉬움 | FF | 순방향 신경망 | 기본 순방향 신경망 | [열기](floors/?f=2) |
| 3층 | 쉬움 | DFF | 심층 순방향 신경망 | 기본 순방향 신경망 | [열기](floors/?f=3) |
| 4층 | 쉬움 | RBF | 방사 기저 함수 신경망 | 기본 순방향 신경망 | [열기](floors/?f=4) |
| 5층 | 쉬움 | ELM | 극한 학습 머신 | 생성·특수 구조 | [열기](floors/?f=5) |
| 6층 | 쉬움 | MC | 마르코프 연쇄 | 에너지·확률 기반 모델 | [열기](floors/?f=6) |
| 7층 | 쉬움 | SVM | 서포트 벡터 머신 | 생성·특수 구조 | [열기](floors/?f=7) |
| 8층 | 쉬움 | KN | 코호넨 네트워크 | 생성·특수 구조 | [열기](floors/?f=8) |
| 9층 | 쉬움 | AE | 오토인코더 | 오토인코더 계열 | [열기](floors/?f=9) |
| 10층 | 보통 | DAE | 잡음 제거 오토인코더 | 오토인코더 계열 | [열기](floors/?f=10) |
| 11층 | 보통 | SAE | 희소 오토인코더 | 오토인코더 계열 | [열기](floors/?f=11) |
| 12층 | 보통 | DCN | 심층 합성곱 신경망 | 합성곱 신경망 | [열기](floors/?f=12) |
| 13층 | 보통 | RNN | 순환 신경망 | 순환 신경망과 기억 | [열기](floors/?f=13) |
| 14층 | 보통 | ESN | 에코 상태 신경망 | 생성·특수 구조 | [열기](floors/?f=14) |
| 15층 | 보통 | GRU | 게이트 순환 유닛 | 순환 신경망과 기억 | [열기](floors/?f=15) |
| 16층 | 보통 | LSTM | 장단기 기억 | 순환 신경망과 기억 | [열기](floors/?f=16) |
| 17층 | 보통 | LSM | 액체 상태 머신 | 생성·특수 구조 | [열기](floors/?f=17) |
| 18층 | 보통 | HN | 홉필드 네트워크 | 에너지·확률 기반 모델 | [열기](floors/?f=18) |
| 19층 | 어려움 | BM | 볼츠만 머신 | 에너지·확률 기반 모델 | [열기](floors/?f=19) |
| 20층 | 어려움 | RBM | 제한 볼츠만 머신 | 에너지·확률 기반 모델 | [열기](floors/?f=20) |
| 21층 | 어려움 | DBN | 심층 신뢰 신경망 | 에너지·확률 기반 모델 | [열기](floors/?f=21) |
| 22층 | 어려움 | DN | 역합성곱 신경망 | 합성곱 신경망 | [열기](floors/?f=22) |
| 23층 | 어려움 | DRN | 심층 잔차 신경망 | 생성·특수 구조 | [열기](floors/?f=23) |
| 24층 | 어려움 | VAE | 변분 오토인코더 | 오토인코더 계열 | [열기](floors/?f=24) |
| 25층 | 어려움 | DCIGN | 심층 합성곱 역그래픽스 신경망 | 합성곱 신경망 | [열기](floors/?f=25) |
| 26층 | 어려움 | GAN | 생성적 적대 신경망 | 생성·특수 구조 | [열기](floors/?f=26) |
| 27층 | 어려움 | NTM | 뉴럴 튜링 머신 | 생성·특수 구조 | [열기](floors/?f=27) |

## 별관 · 잇기와 솎아 내기 · 복권 가설 (`annex/`)

건물 오른쪽의 낮은 건물입니다. 27층 NTM의 마지막 버튼과 건물 첫 화면의 엘리베이터에서 들어갑니다.

- 위층: 8겹으로 촘촘히 이어진 큰 그물
- ① 잇기: CNN→LSTM(사진 설명), 인코더→디코더(번역), 생성자↔판별자(GAN), RBM 쌓기(DBN)
- ② 깊이 쌓기: 겹마다 줄어드는 신호와 지름길(23층)
- ③ 연결 수: 겹 수·폭에 따른 연결 수, 자릿수 막대로 GPT-3까지 비교
- ④ 가지치기: 학습을 마친 그물에서 작은 연결을 잘라만 냈을 때의 경계와 정답률
- ⑤ 복권 가설: 반복 가지치기 후 처음 값 θ₀로 되돌려 학습 vs 새 무작위 값으로 학습

④·⑤의 숫자는 `annex/lt.js`(두 갈래 나선 데이터, 2-16-16-1 그물, 연결 304개)를 node로 돌려 만든 `annex/lt_data.js`의 값입니다. 씨앗 3개 결과를 모두 싣고, 새 무작위 값 쪽은 세 번의 평균과 각 값을 함께 보여 줍니다. 원 논문: Frankle & Carbin (ICLR 2019). 큰 신경망에서는 학습 초반 값으로 되돌려야 한다는 후속 연구(Frankle 외, ICML 2020)도 페이지에 적었습니다.

## 층마다 들어 있는 것

- 전체 보기: 세 줄 요약, 핵심 식(접기·펼치기), 확인 문제 2개(누르면 풀이), 다음 층 버튼, 대표 참고 문헌
- 위층 설계도와 아래 다섯 구역(① 하는 일 · ② 아래층과 견주기 · ③ 핵심 부품 · ④ 그래프 판 · ⑤ 실험)
- ⑥ 구조도 (13층 RNN · 15층 GRU · 16층 LSTM에만): 순환 계열의 작동 원리를 3D로 그린 구역입니다. 「가까이 보기」 버튼으로 하나씩 확대합니다.
  - 펼친 RNN: 고리 하나 = 시간 순서로 풀어 놓은 사슬 (x₀…xₜ → h₀…hₜ)
  - RNN 셀 속: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM 셀 속: 기억 세포 줄 c, σ 문 셋(잊기·받기·내보내기), tanh 후보, ×·+
  - 입출력 유형 5가지: 기본 구조, 일대일, 일대다(사진 설명), 다대일(감성 분석), 다대다(번역), 다대다 동시(영상 프레임 분류)
  - 참고한 그림: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D로 새로 그렸습니다.
- 발표 보기: 위쪽 「발표 보기」를 누르면 설명 칸을 숨기고 3D만 크게 띄웁니다. ←/→ 키로 구역을 넘기고 Esc로 나갑니다. 주소 끝에 `&present=1`(로비는 `?present=1`)을 붙이면 바로 발표 보기로 열립니다.

## 폴더 구조

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D는 three.js 0.170을 CDN에서 불러옵니다.
- `chars3d/lab3d.js`의 원본은 [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)입니다. 원본을 고치면 이 사본도 바꿉니다.
- 층의 순서나 문구를 바꿀 때는 `floors/data.js`의 `FLOORS`만 고치면 건물 첫 화면과 층 페이지에 함께 반영됩니다. 실험을 고칠 때는 `floors/demos.js`에서 그 층의 약어(예: `LSTM`)를 찾습니다.
- 실험의 숫자는 모두 페이지 안에서 계산합니다. 단순화한 실험은 화면의 실험 아래에 그 사실을 적어 두었습니다.

## 로비 참고

구성은 인포그래픽 「Mathematics Behind AI」(ML Tut)를 참고했습니다. 3D 장면과 설명문은 새로 만들었습니다. 화면의 수치는 개념 설명용 예시입니다.

## 저작권

캐릭터 이름·설정 © 안상선. 그림·모델은 저작권자의 허락 없이 쓸 수 없습니다.

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.

---

<a id="en"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. You turn them around and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.en.html
- Text by Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector in the top menu bar, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Add something like `?lang=en` to the end of the address to open that language directly.
- Language edition files are named in the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 networks and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and the floors are arranged from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Topics on "how learning happens" — gradient descent, learning rate, batch, epoch — are pointed to the lobby and to chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Floor | Difficulty | Abbreviation | Name | Group | State |
|---|---|---|---|---|---|
| Lobby | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function neural network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | Recurrent neural network | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional neural network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. You enter from the last button on the NTM on floor 27 and from the elevator on the building's first screen.

- Upper level: one large net of eight tightly connected parts
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Stacking deep: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Number of connections: the count of connections by layers and width, compared up to GPT-3 with digit-length bars
- ④ Pruning: the boundary and accuracy when small connections are cut from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, training from the original values θ₀ versus training from new random values

The figures in ④ and ⑤ are values from `annex/lt_data.js`, made by running `annex/lt.js` (two-spiral data, a 2-16-16-1 net, 304 connections) in node. All results from three seeds are shown; for the new random values, the average of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020), which says that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: a three-line summary, the key formula (fold/unfold), two check questions (press to see the solution), the next-floor button, and representative references
- The upper floor diagram and five sections below it: ① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiments
- ⑥ Structure diagram (only floors 13 RNN · 15 GRU · 16 LSTM): a section that draws how recurrent families work in 3D. Use the "Look closer" button to enlarge each part.
  - Unrolled RNN: one loop = a chain unrolled in time order (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: the memory cell line c, three σ gates (forget, input, output), the tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many simultaneous (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D view. Turn sections with the ←/→ keys and exit with Esc. Adding `&present=1` to the end of the address (`?present=1` for the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D views load three.js 0.170 from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected on both the building's first screen and the floor pages. To change an experiment, find the floor's abbreviation (e.g. `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page. Where an experiment is simplified, the fact is noted below it on screen.

## Lobby reference

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly made. The figures on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Figures and models may not be used without permission from the copyright holder.

---

<a id="zh"></a>

# 神经网络研究所 — 用 3D 讲解 AI

这是一座27层的楼，逐层以3D查看27种神经网络。可以旋转观察，也可以改变数值来阅读。

- 网站：https://adminmrobo.github.io/ai_in_3d/index.zh.html
- 文 · 安相善（M-Robo 公司 CEO）

## 语言

本系列提供韩文原版以及6种外语版本。

- 选择方法：可在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持的语言，则会自动切换到对应语言版。通过译文地址访问时则直接打开。
- 在网址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## 楼层构成

27种及其分组依照[神经网络结构图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)，楼层按由易到难排列（1~9层为简单，10~18层为中等，19~27层为困难）。
关于梯度下降、学习率、批量、轮次等“如何学习”的内容，大厅及[Fish Market 实验室](https://adminmrobo.github.io/fish_market_learning_epoch_etc/)第2、3章有相应说明。
原始图表：Stefan Leijnen & Fjodor van Veen，“The Neural Network Zoo”（CC BY）。

| 层 | 难度 | 缩写 | 名称 | 分组 | 状态 |
|---|---|---|---|---|---|
| 大厅 | - | - | AI背后的数学（[`math_behind_ai/`](math_behind_ai/)） | 所有楼层的共同基础 | 公开 |
| 第1层 | 简单 | P | 感知机 | 基本前馈神经网络 | [打开](floors/?f=1) |
| 第2层 | 简单 | FF | 前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=2) |
| 第3层 | 简单 | DFF | 深度前馈神经网络 | 基本前馈神经网络 | [打开](floors/?f=3) |
| 第4层 | 简单 | RBF | 径向基函数神经网络 | 基本前馈神经网络 | [打开](floors/?f=4) |
| 第5层 | 简单 | ELM | 极限学习机 | 生成与特殊结构 | [打开](floors/?f=5) |
| 第6层 | 简单 | MC | 马尔可夫链 | 基于能量与概率的模型 | [打开](floors/?f=6) |
| 第7层 | 简单 | SVM | 支持向量机 | 生成与特殊结构 | [打开](floors/?f=7) |
| 第8层 | 简单 | KN | 科霍宁网络 | 生成与特殊结构 | [打开](floors/?f=8) |
| 第9层 | 简单 | AE | 自编码器 | 自编码器系列 | [打开](floors/?f=9) |
| 第10层 | 中等 | DAE | 去噪自编码器 | 自编码器系列 | [打开](floors/?f=10) |
| 第11层 | 中等 | SAE | 稀疏自编码器 | 自编码器系列 | [打开](floors/?f=11) |
| 第12层 | 中等 | DCN | 深度卷积神经网络 | 卷积神经网络 | [打开](floors/?f=12) |
| 第13层 | 中等 | RNN | 循环神经网络 | 循环神经网络与记忆 | [打开](floors/?f=13) |
| 第14层 | 中等 | ESN | 回声状态网络 | 生成与特殊结构 | [打开](floors/?f=14) |
| 第15层 | 中等 | GRU | 门控循环单元 | 循环神经网络与记忆 | [打开](floors/?f=15) |
| 第16层 | 中等 | LSTM | 长短期记忆 | 循环神经网络与记忆 | [打开](floors/?f=16) |
| 第17层 | 中等 | LSM | 液态状态机 | 生成与特殊结构 | [打开](floors/?f=17) |
| 第18层 | 中等 | HN | 霍普菲尔德网络 | 基于能量与概率的模型 | [打开](floors/?f=18) |
| 第19层 | 困难 | BM | 玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=19) |
| 第20层 | 困难 | RBM | 受限玻尔兹曼机 | 基于能量与概率的模型 | [打开](floors/?f=20) |
| 第21层 | 困难 | DBN | 深度信念网络 | 基于能量与概率的模型 | [打开](floors/?f=21) |
| 第22层 | 困难 | DN | 反卷积神经网络 | 卷积神经网络 | [打开](floors/?f=22) |
| 第23层 | 困难 | DRN | 深度残差网络 | 生成与特殊结构 | [打开](floors/?f=23) |
| 第24层 | 困难 | VAE | 变分自编码器 | 自编码器系列 | [打开](floors/?f=24) |
| 第25层 | 困难 | DCIGN | 深度卷积逆图形网络 | 卷积神经网络 | [打开](floors/?f=25) |
| 第26层 | 困难 | GAN | 生成对抗网络 | 生成与特殊结构 | [打开](floors/?f=26) |
| 第27层 | 困难 | NTM | 神经图灵机 | 生成与特殊结构 | [打开](floors/?f=27) |

## 附楼 · 连接与修剪 · 彩票假说（`annex/`）

这是位于大楼右侧的一座较矮的楼。可以从第27层NTM的最后按钮以及大楼首页的电梯进入。

- 上层：8层密集相连的大网
- ① 连接：CNN→LSTM（图片描述）、编码器→解码器（翻译）、生成器↔判别器（GAN）、RBM堆叠（DBN）
- ② 深层堆叠：每层递减的信号与捷径（第23层）
- ③ 连接数：随层数与宽度变化的连接数，用数量级条形图比较至GPT-3
- ④ 剪枝：对训练完成的网络剪掉小连接后，边界与正确率的变化
- ⑤ 彩票假说：反复剪枝后回到初始值θ₀重新训练 vs 用新的随机值训练

④、⑤中的数字来自运行`annex/lt.js`（双螺旋数据，2-16-16-1网络，304个连接）并通过node生成的`annex/lt_data.js`。页面列出了三个种子的全部结果，新随机值一侧同时显示三次的平均值及各次数值。原论文：Frankle & Carbin（ICLR 2019）。页面也记录了后续研究（Frankle 等，ICML 2020）指出大型网络需要回到训练早期的值。

## 每层包含的内容

- 整体视图：三句话摘要、核心公式（可折叠展开）、两道练习题（点击查看解答）、下一层按钮、代表性参考文献
- 上层的示意图与下方五个区域（① 作用 · ② 与下层比较 · ③ 核心部件 · ④ 图表面板 · ⑤ 实验）
- ⑥ 结构图（仅第13层RNN、第15层GRU、第16层LSTM）：以3D展示循环类结构的工作原理。通过「近看」按钮可逐一放大。
  - 展开的RNN：一个环 = 按时间顺序展开的链（x₀…xₜ → h₀…hₜ）
  - RNN单元内部：hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM单元内部：记忆细胞线c，三个σ门（遗忘、写入、输出），tanh候选，×与+
  - 五种输入输出类型：基本结构、一对一、一对多（图片描述）、多对一（情感分析）、多对多（翻译）、同步多对多（视频帧分类）
  - 参考的图：Olah (2015) Understanding LSTM Networks、Karpathy (2015) The Unreasonable Effectiveness of RNNs、CS231n Lecture 10 (2017)。3D为重新绘制。
- 演示模式：点击上方「演示模式」会隐藏说明栏，只放大显示3D。按←/→键切换区域，按Esc退出。在网址末尾加上 `&present=1`（大厅为 `?present=1`）即可直接以演示模式打开。

## 文件夹结构

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D部分从CDN加载 three.js 0.170。
- `chars3d/lab3d.js`的原版为[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。修改原版时，此副本也会随之改变。
- 修改楼层的顺序或文案时，只需修改`floors/data.js`中的`FLOORS`，大楼首页与楼层页面会同时更新。修改实验时，在`floors/demos.js`中查找该层的缩写（例如 `LSTM`）。
- 实验中的数字均在页面内计算。对简化后的实验，已在页面实验下方注明该事实。

## 大厅参考

结构参考了信息图「Mathematics Behind AI」（ML Tut）。3D场景与说明文字为重新制作。页面中的数值仅为概念说明用的示例。

## 版权

角色名与设定 © 安相善。图像与模型未经版权所有者许可不得使用。

---

<a id="ja"></a>

# Neural Network Lab — AI explained in 3D

A 27-floor building where you look at 27 kinds of neural networks, one floor at a time, in 3D. Rotate them and change values to read along.

- Site: https://adminmrobo.github.io/ai_in_3d/index.ja.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps that language.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Floor layout

The 27 types and their groupings follow the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), and floors are ordered from easy to hard (floors 1–9 easy, 10–18 medium, 19–27 hard).
Content on "how learning happens" — gradient descent, learning rate, batch, epoch — is covered in the lobby and in chapters 2 and 3 of the [Fish Market Lab](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Original chart: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| 階 | Difficulty | Abbreviation | Name | Group | 状態 |
|---|---|---|---|---|---|
| ロビー | - | - | The math behind AI ([`math_behind_ai/`](math_behind_ai/)) | Common foundation for all floors | Public |
| Floor 1 | Easy | P | Perceptron | Basic feedforward neural network | [Open](floors/?f=1) |
| Floor 2 | Easy | FF | Feedforward neural network | Basic feedforward neural network | [Open](floors/?f=2) |
| Floor 3 | Easy | DFF | Deep feedforward neural network | Basic feedforward neural network | [Open](floors/?f=3) |
| Floor 4 | Easy | RBF | Radial basis function network | Basic feedforward neural network | [Open](floors/?f=4) |
| Floor 5 | Easy | ELM | Extreme learning machine | Generative and special structures | [Open](floors/?f=5) |
| Floor 6 | Easy | MC | Markov chain | Energy- and probability-based models | [Open](floors/?f=6) |
| Floor 7 | Easy | SVM | Support vector machine | Generative and special structures | [Open](floors/?f=7) |
| Floor 8 | Easy | KN | Kohonen network | Generative and special structures | [Open](floors/?f=8) |
| Floor 9 | Easy | AE | Autoencoder | Autoencoder family | [Open](floors/?f=9) |
| Floor 10 | Medium | DAE | Denoising autoencoder | Autoencoder family | [Open](floors/?f=10) |
| Floor 11 | Medium | SAE | Sparse autoencoder | Autoencoder family | [Open](floors/?f=11) |
| Floor 12 | Medium | DCN | Deep convolutional neural network | Convolutional neural network | [Open](floors/?f=12) |
| Floor 13 | Medium | RNN | 再帰型ニューラルネットワーク | Recurrent neural network and memory | [Open](floors/?f=13) |
| Floor 14 | Medium | ESN | Echo state network | Generative and special structures | [Open](floors/?f=14) |
| Floor 15 | Medium | GRU | Gated recurrent unit | Recurrent neural network and memory | [Open](floors/?f=15) |
| Floor 16 | Medium | LSTM | Long short-term memory | Recurrent neural network and memory | [Open](floors/?f=16) |
| Floor 17 | Medium | LSM | Liquid state machine | Generative and special structures | [Open](floors/?f=17) |
| Floor 18 | Medium | HN | Hopfield network | Energy- and probability-based models | [Open](floors/?f=18) |
| Floor 19 | Hard | BM | Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=19) |
| Floor 20 | Hard | RBM | Restricted Boltzmann machine | Energy- and probability-based models | [Open](floors/?f=20) |
| Floor 21 | Hard | DBN | Deep belief network | Energy- and probability-based models | [Open](floors/?f=21) |
| Floor 22 | Hard | DN | Deconvolutional network | Convolutional neural network | [Open](floors/?f=22) |
| Floor 23 | Hard | DRN | Deep residual network | Generative and special structures | [Open](floors/?f=23) |
| Floor 24 | Hard | VAE | Variational autoencoder | Autoencoder family | [Open](floors/?f=24) |
| Floor 25 | Hard | DCIGN | Deep convolutional inverse graphics network | Convolutional neural network | [Open](floors/?f=25) |
| Floor 26 | Hard | GAN | Generative adversarial network | Generative and special structures | [Open](floors/?f=26) |
| Floor 27 | Hard | NTM | Neural Turing machine | Generative and special structures | [Open](floors/?f=27) |

## Annex · connecting and pruning · lottery ticket hypothesis (`annex/`)

A low building to the right of the main building. Enter from the last button of the 27th-floor NTM and from the elevator on the building's first screen.

- Upper floor: a large net with eight densely connected layers
- ① Connecting: CNN→LSTM (image captioning), encoder→decoder (translation), generator↔discriminator (GAN), stacking RBMs (DBN)
- ② Deep stacking: signals that fade layer by layer, and shortcuts (floor 23)
- ③ Connection count: number of connections by layers and width, with digit-length bars comparing up to GPT-3
- ④ Pruning: the boundary and accuracy when small connections are cut away from a trained net
- ⑤ Lottery ticket hypothesis: after repeated pruning, retrain from the initial values θ₀ vs from new random values

The numbers in ④ and ⑤ come from `annex/lt_data.js` (two-spiral data, a 2-16-16-1 net, 304 connections), produced by running `annex/lt.js` with node. Results for 3 seeds are all shown; for the new-random-values case, the mean of three runs and each value are shown together. Original paper: Frankle & Carbin (ICLR 2019). The page also notes the follow-up work (Frankle et al., ICML 2020) that for large networks one must rewind to early-training values.

## What each floor contains

- Full view: three-line summary, key formulas (collapsible), two check questions (solutions on click), next-floor button, representative references
- Blueprint at the top and five sections below (① what it does · ② comparison with the floor below · ③ core parts · ④ graph panel · ⑤ experiment)
- ⑥ Structure diagram (only on floors 13 RNN · 15 GRU · 16 LSTM): a section drawing how recurrent-family operation works in 3D. Use the "Close look" button to magnify one part at a time.
  - Unrolled RNN: one loop = a chain unrolled along time (x₀…xₜ → h₀…hₜ)
  - Inside an RNN cell: hₜ₋₁ + xₜ → tanh → hₜ
  - Inside an LSTM cell: a memory-cell line c, three σ gates (forget, input, output), a tanh candidate, and ×, +
  - Five input-output types: basic structure, one-to-one, one-to-many (image captioning), many-to-one (sentiment analysis), many-to-many (translation), many-to-many synced (video frame classification)
  - Figures referenced: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Newly drawn in 3D.
- Presentation view: pressing "Presentation view" at the top hides the explanation panel and enlarges only the 3D. Move between sections with the ←/→ keys and exit with Esc. Appending `&present=1` to the address (`?present=1` in the lobby) opens it directly in presentation view.

## Folder structure

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- The 3D uses three.js 0.170, loaded from a CDN.
- The original of `chars3d/lab3d.js` is [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). If you change the original, this copy changes too.
- To change the order or wording of floors, edit only `FLOORS` in `floors/data.js`; it is reflected in both the building's first screen and the floor pages. To change an experiment, find that floor's abbreviation (e.g., `LSTM`) in `floors/demos.js`.
- All numbers in the experiments are computed on the page itself. Where an experiment is simplified, the page notes that directly below it.

## Lobby references

The layout was based on the infographic "Mathematics Behind AI" (ML Tut). The 3D scenes and explanatory text were newly created. The numbers on screen are examples for explaining concepts.

## Copyright

Character names and settings © Ahn Sangsun. Pictures and models may not be used without permission from the copyright holder.

---

<a id="uz"></a>

# Neyron tarmoqlar laboratoriyasi — AI ni 3D da tushuntirish

Neyron tarmoq 27 turini qatlam-qatlam 3D da koʻrib chiqadigan 27 qavatli bino. Aylantirib koʻring, qiymatlarni oʻzgartirib oʻqing.

- Sayt: https://adminmrobo.github.io/ai_in_3d/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifa yuqoridagi menyudagi 🌐 til tanlash katakchasidan yoki oʻng pastdagi 🌐 bannerdan tanlanadi. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Qavatlar tuzilishi

27 tur va guruhlar [Neyron tarmoq tuzilmalari atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) boʻyicha, qavatlar oddiydan murakkabga qarab joylashtirilgan (1–9 qavat oson, 10–18 qavat oʻrtacha, 19–27 qavat qiyin).
Gradiyent tushish, oʻrganish tezligi, batch, epoch kabi "qanday oʻrganiladi" haqidagi mavzular lobbi va [Fish Market laboratoriyasi](https://adminmrobo.github.io/fish_market_learning_epoch_etc/) 2- va 3-boblariga yoʻnaltiriladi.
Asl diagramma: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Qavat | Darajasi | Qisqartma | Nomi | Guruh | Holati |
|---|---|---|---|---|---|
| Lobbi | - | - | AI ortidagi matematika ([`math_behind_ai/`](math_behind_ai/)) | Barcha qavatlar uchun umumiy asos | Ochiq |
| 1-qavat | Oson | P | Perseptron | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=1) |
| 2-qavat | Oson | FF | Oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=2) |
| 3-qavat | Oson | DFF | Chuqur oldinga yoʻnalishli neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=3) |
| 4-qavat | Oson | RBF | Radial bazis funksiyali neyron tarmoq | Asosiy oldinga yoʻnalishli neyron tarmoq | [Ochish](floors/?f=4) |
| 5-qavat | Oson | ELM | Ekstremal oʻrganish mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=5) |
| 6-qavat | Oson | MC | Markov zanjiri | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=6) |
| 7-qavat | Oson | SVM | Support vector machine | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=7) |
| 8-qavat | Oson | KN | Kohonen tarmogʻi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=8) |
| 9-qavat | Oson | AE | Autoencoder | Autoencoder oilasi | [Ochish](floors/?f=9) |
| 10-qavat | Oʻrtacha | DAE | Shovqinni tozalovchi autoencoder | Autoencoder oilasi | [Ochish](floors/?f=10) |
| 11-qavat | Oʻrtacha | SAE | Siyrak autoencoder | Autoencoder oilasi | [Ochish](floors/?f=11) |
| 12-qavat | Oʻrtacha | DCN | Chuqur konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=12) |
| 13-qavat | Oʻrtacha | RNN | rekurrent neyron tarmoq | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=13) |
| 14-qavat | Oʻrtacha | ESN | Echo state neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=14) |
| 15-qavat | Oʻrtacha | GRU | Gated recurrent unit | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=15) |
| 16-qavat | Oʻrtacha | LSTM | Uzoq qisqa muddatli xotira | Rekurrent neyron tarmoq va xotira | [Ochish](floors/?f=16) |
| 17-qavat | Oʻrtacha | LSM | Suyuq holat mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=17) |
| 18-qavat | Oʻrtacha | HN | Hopfield tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=18) |
| 19-qavat | Qiyin | BM | Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=19) |
| 20-qavat | Qiyin | RBM | Cheklangan Boltzmann mashinasi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=20) |
| 21-qavat | Qiyin | DBN | Chuqur ishonch tarmogʻi | Energiya va ehtimolga asoslangan modellar | [Ochish](floors/?f=21) |
| 22-qavat | Qiyin | DN | Teskari konvolyutsion neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=22) |
| 23-qavat | Qiyin | DRN | Chuqur qoldiqli neyron tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=23) |
| 24-qavat | Qiyin | VAE | Variatsion autoencoder | Autoencoder oilasi | [Ochish](floors/?f=24) |
| 25-qavat | Qiyin | DCIGN | Chuqur konvolyutsion teskari grafika neyron tarmoq | Konvolyutsion neyron tarmoq | [Ochish](floors/?f=25) |
| 26-qavat | Qiyin | GAN | Generativ raqobatlashuvchi tarmoq | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=26) |
| 27-qavat | Qiyin | NTM | Neyron Turing mashinasi | Generativ va maxsus tuzilmalar | [Ochish](floors/?f=27) |

## Qoʻshimcha bino · ulash va kesish · lotereya gipotezasi (`annex/`)

Bino oʻng tomonidagi past bino. 27-qavat NTM ning oxirgi tugmasi va bino birinchi sahifasidagi liftdan kiriladi.

- Yuqori qavat: 8 qatlamli zich katta toʻr
- ① Ulash: CNN→LSTM (rasm tavsifi), kodlovchi→dekoder (tarjima), generator↔diskriminator (GAN), RBM ni qatlamlash (DBN)
- ② Chuqur qatlamlash: har qatlamda kamayuvchi signal va qisqa yoʻl (23-qavat)
- ③ Ulanishlar soni: qatlamlar soni va kenglikka koʻra ulanishlar soni, razryad ustunlari bilan GPT-3 gacha solishtirish
- ④ Kesish: oʻrganib boʻlingan toʻrdan kichik ulanishlarni kesib tashlaganda chegara va toʻgʻri javob foizi
- ⑤ Lotereya gipotezasi: takroriy kesishdan keyin boshlangʻich qiymat θ₀ ga qaytarib oʻrganish va yangi tasodifiy qiymatlar bilan oʻrganish solishtirilishi

④ va ⑤ dagi raqamlar `annex/lt.js` (ikki tarmoqli spiral maʼlumot, 2-16-16-1 toʻr, 304 ulanish) ni node orqali ishga tushirib yaratilgan `annex/lt_data.js` qiymatlari. 3 ta urugʻ natijasi toʻliq berilgan, yangi tasodifiy qiymatlar uchun uch marta oʻrtacha va har bir qiymat koʻrsatilgan. Asl maqola: Frankle & Carbin (ICLR 2019). Katta neyron tarmoqlarda boshlangʻich qiymatga qaytarish kerakligi haqidagi keyingi tadqiqot (Frankle va boshqalar, ICML 2020) ham sahifada qayd etilgan.

## Har bir qavatda nimalar bor

- Toʻliq koʻrinish: uch qatorli xulosa, asosiy formula (yigʻish/yoyish), 2 ta tekshiruv savoli (bosilganda yechim chiqadi), keyingi qavat tugmasi, asosiy adabiyotlar
- Yuqori qavat chizmasi va pastdagi besh boʻlim (① Nima qiladi · ② Pastki qavat bilan solishtirish · ③ Asosiy qismlar · ④ Grafik taxta · ⑤ Tajriba)
- ⑥ Tuzilma chizmasi (faqat 13-qavat RNN · 15-qavat GRU · 16-qavat LSTM da): rekurrent oilaning ishlash tamoyili 3D da chizilgan boʻlim. «Yaqindan koʻrish» tugmasi bilan birma-bir kattalashtiriladi.
  - Yoyilgan RNN: bitta halqa = vaqt tartibida yoyilgan zanjir (x₀…xₜ → h₀…hₜ)
  - RNN katakchasi ichida: hₜ₋₁ + xₜ → tanh → hₜ
  - LSTM katakchasi ichida: xotira hujayrasi chizigʻi c, σ eshiklar uchligi (unutish·qabul·chiqarish), tanh nomzod, ×·+
  - Kirish-chiqish turlari 5 ta: asosiy tuzilma, bir-biriga, bir-koʻp (rasm tavsifi), koʻp-bir (his tahlili), koʻp-koʻp (tarjima), koʻp-koʻp bir vaqtda (video kadrlarini tasniflash)
  - Foydalanilgan rasmlar: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). 3D da yangidan chizilgan.
- Taqdimot rejimi: yuqoridagi «Taqdimot rejimi» tugmasi tavsif matnini yashirib, faqat 3D ni katta qilib koʻrsatadi. ←/→ tugmalari bilan boʻlimlar almashadi, Esc bilan chiqiladi. Manzil oxiriga `&present=1` (lobbi uchun `?present=1`) qoʻshilsa, bevosita taqdimot rejimida ochiladi.

## Papka tuzilmasi

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D uchun three.js 0.170 CDN dan yuklanadi.
- `chars3d/lab3d.js` ning asl nusxasi [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) dir. Asl nusxa oʻzgartirilsa, bu nusxa ham oʻzgaradi.
- Qavatlar tartibi yoki matnlarni oʻzgartirish uchun faqat `floors/data.js` dagi `FLOORS` tahrirlanadi, u bino birinchi sahifasi va qavat sahifalariga birga taalluqli boʻladi. Tajribalarni tahrirlash uchun `floors/demos.js` da shu qavatning qisqartmasi (masalan, `LSTM`) topiladi.
- Tajribadagi barcha raqamlar sahifada hisoblanadi. Soddalashtirilgan tajribalar ostida bu haqda izoh berilgan.

## Lobbi uchun manbalar

Tuzilishi «Mathematics Behind AI» (ML Tut) infografikasidan olingan. 3D sahna va tavsif matnlari yangidan yaratilgan. Ekrandagi raqamlar tushuntirish uchun misollardir.

## Mualliflik huquqi

Qahramon nomlari va sozlamalari © Ahn Sangsun. Rasmlar va modellardan mualliflik huquqi egasining ruxsatisiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Лаборатория нейросетей — ИИ в 3D

Это 27-этажное здание, в котором 27 видов нейросетей рассматриваются в 3D по одному этажу. Вращайте их и меняйте значения, чтобы разобраться.

- Сайт: https://adminmrobo.github.io/ai_in_3d/index.ru.html
- Текст · Ан Сангсун (генеральный директор M-Robo)

## Язык

Эту серию можно смотреть на корейском оригинале и на 6 иностранных языках.

- Выбор: в верхнем меню выберите поле 🌐 язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Адреса переводов открываются как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу что-то вроде `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Устройство этажей

Состав 27 видов и группы соответствуют [Атласу структур нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), а этажи расположены от простого к сложному (1–9 этажи — легко, 10–18 — средне, 19–27 — трудно).
Вопросы о том, "как учится модель" — градиентный спуск, скорость обучения, батч, эпохи — направляют в холл и во 2-ю и 3-ю главы [Лаборатории Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Исходная схема: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| этаж | Сложность | Сокращение | Название | Группа | Состояние |
|---|---|---|---|---|---|
| Холл | - | - | Математика за ИИ ([`math_behind_ai/`](math_behind_ai/)) | Общая основа для всех этажей | Открыто |
| 1 этаж | Легко | P | Перцептрон | Базовая нейросеть прямого распространения | [Открыть](floors/?f=1) |
| 2 этаж | Легко | FF | Нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=2) |
| 3 этаж | Легко | DFF | Глубокая нейросеть прямого распространения | Базовая нейросеть прямого распространения | [Открыть](floors/?f=3) |
| 4 этаж | Легко | RBF | Сеть радиальных базисных функций | Базовая нейросеть прямого распространения | [Открыть](floors/?f=4) |
| 5 этаж | Легко | ELM | Машина экстремального обучения | Генеративные и специальные структуры | [Открыть](floors/?f=5) |
| 6 этаж | Легко | MC | Цепи Маркова | Модели на основе энергии и вероятности | [Открыть](floors/?f=6) |
| 7 этаж | Легко | SVM | Метод опорных векторов | Генеративные и специальные структуры | [Открыть](floors/?f=7) |
| 8 этаж | Легко | KN | Сеть Кохонена | Генеративные и специальные структуры | [Открыть](floors/?f=8) |
| 9 этаж | Легко | AE | Автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=9) |
| 10 этаж | Средне | DAE | Шумоподавляющий автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=10) |
| 11 этаж | Средне | SAE | Разреженный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=11) |
| 12 этаж | Средне | DCN | Глубокая свёрточная сеть | Свёрточная нейросеть | [Открыть](floors/?f=12) |
| 13 этаж | Средне | RNN | рекуррентная нейронная сеть | Рекуррентные сети и память | [Открыть](floors/?f=13) |
| 14 этаж | Средне | ESN | Нейросеть с эхо-состояниями | Генеративные и специальные структуры | [Открыть](floors/?f=14) |
| 15 этаж | Средне | GRU | Блок с управляемой рекуррентностью | Рекуррентные сети и память | [Открыть](floors/?f=15) |
| 16 этаж | Средне | LSTM | Долгая краткосрочная память | Рекуррентные сети и память | [Открыть](floors/?f=16) |
| 17 этаж | Средне | LSM | Машина с жидким состоянием | Генеративные и специальные структуры | [Открыть](floors/?f=17) |
| 18 этаж | Средне | HN | Сеть Хопфилда | Модели на основе энергии и вероятности | [Открыть](floors/?f=18) |
| 19 этаж | Трудно | BM | Машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=19) |
| 20 этаж | Трудно | RBM | Ограниченная машина Больцмана | Модели на основе энергии и вероятности | [Открыть](floors/?f=20) |
| 21 этаж | Трудно | DBN | Глубокая сеть доверия | Модели на основе энергии и вероятности | [Открыть](floors/?f=21) |
| 22 этаж | Трудно | DN | Деконволюционная сеть | Свёрточная нейросеть | [Открыть](floors/?f=22) |
| 23 этаж | Трудно | DRN | Глубокая остаточная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=23) |
| 24 этаж | Трудно | VAE | Вариационный автоэнкодер | Семейство автоэнкодеров | [Открыть](floors/?f=24) |
| 25 этаж | Трудно | DCIGN | Глубокая свёрточная сеть обратной графики | Свёрточная нейросеть | [Открыть](floors/?f=25) |
| 26 этаж | Трудно | GAN | Генеративно-состязательная сеть | Генеративные и специальные структуры | [Открыть](floors/?f=26) |
| 27 этаж | Трудно | NTM | Нейронная машина Тьюринга | Генеративные и специальные структуры | [Открыть](floors/?f=27) |

## Флигель · соединения и обрезка · гипотеза лотерейного билета (`annex/`)

Это низкое здание справа от основного. Вход — через последнюю кнопку NTM на 27 этаже и через лифт на первом экране здания.

- Верхний этаж: большая сеть из 8 плотно связанных слоёв
- ① Соединение: CNN→LSTM (описание фото), кодировщик→декодер (перевод), генератор↔дискриминатор (GAN), наложение RBM (DBN)
- ② Глубокое наложение: сигнал, который слабеет от слоя к слою, и обходные пути (23 этаж)
- ③ Число связей: количество связей в зависимости от числа слоёв и ширины, сравнение до GPT-3 по столбикам разрядов
- ④ Обрезка: граница и точность после обрезки малых связей в уже обученной сети
- ⑤ Гипотеза лотерейного билета: обучение после повторной обрезки с возвратом к исходным значениям θ₀ против обучения со свежими случайными значениями

Цифры ④ и ⑤ получены запуском `annex/lt.js` (данные двух спиралей, сеть 2-16-16-1, 304 связи) через node и хранятся в `annex/lt_data.js`. Приведены результаты всех трёх затравок; для свежих случайных значений показаны среднее по трём запускам и каждое значение отдельно. Исходная статья: Frankle & Carbin (ICLR 2019). На странице также указано последующее исследование (Frankle и др., ICML 2020), которое показало, что для больших сетей нужно возвращаться к значениям из начала обучения.

## Что есть на каждом этаже

- Общий вид: три строки сводки, основная формула (сворачивается и разворачивается), два вопроса с проверкой (ответ показывается по нажатию), кнопка следующего этажа, основная литература
- Схема верхнего уровня и пять разделов ниже (① что делает · ② сравнение с предыдущим этажом · ③ ключевые детали · ④ панель графика · ⑤ эксперимент)
- ⑥ Схема строения (только 13 этаж RNN · 15 этаж GRU · 16 этаж LSTM): раздел, где в 3D показано, как работают рекуррентные сети. Кнопка «Крупный план» увеличивает каждую часть по очереди.
  - Развёрнутая RNN: одно звено = цепочка, разложенная по времени (x₀…xₜ → h₀…hₜ)
  - Внутри ячейки RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Внутри ячейки LSTM: линия ячейки памяти c, три ворота σ (забывание, приём, выход), кандидат tanh, операции × и +
  - 5 типов входов и выходов: базовая структура, один-к-одному, один-ко-многим (описание фото), многие-к-одному (анализ тональности), многие-ко-многим (перевод), многие-ко-многим синхронно (классификация кадров видео)
  - Использованные рисунки: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Нарисовано заново в 3D.
- Режим показа: кнопка «Режим показа» вверху скрывает панель пояснений и открывает только 3D на весь экран. Переход между разделами — клавишами ←/→, выход — Esc. Чтобы сразу открыть режим показа, добавьте в адрес `&present=1` (для холла — `?present=1`).

## Структура папок

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- Для 3D используется three.js 0.170, загружаемый с CDN.
- Исходник `chars3d/lab3d.js` — [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Если исходник изменить, эта копия тоже изменится.
- Чтобы поменять порядок или формулировки этажей, достаточно изменить `FLOORS` в `floors/data.js` — изменения появятся и на первом экране здания, и на страницах этажей. Чтобы изменить эксперимент, найдите сокращение этажа (например, `LSTM`) в `floors/demos.js`.
- Все цифры в экспериментах вычисляются прямо на странице. Там, где эксперимент упрощён, под ним на экране сказано об этом.

## Примечания к холлу

Состав опирался на инфографику «Mathematics Behind AI» (ML Tut). 3D-сцены и тексты созданы заново. Цифры на экране — примеры для объяснения понятий.

## Авторские права

Имена и сеттинг персонажей © Ан Сангсун. Изображения и модели нельзя использовать без разрешения правообладателя.

---

<a id="vi"></a>

# Viện Mạng nơ-ron — AI giải thích bằng 3D

Đây là tòa nhà 27 tầng, mỗi tầng xem 3D một loại trong 27 loại mạng nơ-ron. Xoay để xem và thay đổi giá trị để đọc.

- Trang: https://adminmrobo.github.io/ai_in_3d/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_in_3d/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc tầng

27 loại và các nhóm theo [Atlas cấu trúc mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), các tầng xếp từ dễ đến khó (tầng 1~9 dễ, 10~18 trung bình, 19~27 khó).
Nội dung về "học như thế nào" như hạ gradient, tốc độ học, batch, epoch được dẫn sang sảnh và chương 2·3 của [Phòng thí nghiệm Fish Market](https://adminmrobo.github.io/fish_market_learning_epoch_etc/).
Biểu đồ gốc: Stefan Leijnen & Fjodor van Veen, "The Neural Network Zoo" (CC BY).

| Tầng | Độ khó | Viết tắt | Tên | Nhóm | Trạng thái |
|---|---|---|---|---|---|
| Sảnh | - | - | Toán học đằng sau AI ([`math_behind_ai/`](math_behind_ai/)) | Nền tảng chung cho mọi tầng | Công khai |
| Tầng 1 | Dễ | P | Perceptron | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=1) |
| Tầng 2 | Dễ | FF | Mạng lan truyền thẳng | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=2) |
| Tầng 3 | Dễ | DFF | Mạng lan truyền thẳng sâu | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=3) |
| Tầng 4 | Dễ | RBF | Mạng hàm cơ sở bán kính | Mạng nơ-ron lan truyền thẳng cơ bản | [Mở](floors/?f=4) |
| Tầng 5 | Dễ | ELM | Máy học cực hạn | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=5) |
| Tầng 6 | Dễ | MC | Chuỗi Markov | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=6) |
| Tầng 7 | Dễ | SVM | Máy vector hỗ trợ | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=7) |
| Tầng 8 | Dễ | KN | Mạng Kohonen | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=8) |
| Tầng 9 | Dễ | AE | Autoencoder | Nhóm autoencoder | [Mở](floors/?f=9) |
| Tầng 10 | Trung bình | DAE | Autoencoder khử nhiễu | Nhóm autoencoder | [Mở](floors/?f=10) |
| Tầng 11 | Trung bình | SAE | Autoencoder thưa | Nhóm autoencoder | [Mở](floors/?f=11) |
| Tầng 12 | Trung bình | DCN | Mạng tích chập sâu | Mạng tích chập | [Mở](floors/?f=12) |
| Tầng 13 | Trung bình | RNN | mạng nơ-ron hồi quy | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=13) |
| Tầng 14 | Trung bình | ESN | Mạng trạng thái tiếng vọng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=14) |
| Tầng 15 | Trung bình | GRU | Đơn vị hồi quy có cổng | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=15) |
| Tầng 16 | Trung bình | LSTM | Bộ nhớ ngắn-dài hạn | Mạng hồi quy và bộ nhớ | [Mở](floors/?f=16) |
| Tầng 17 | Trung bình | LSM | Máy trạng thái lỏng | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=17) |
| Tầng 18 | Trung bình | HN | Mạng Hopfield | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=18) |
| Tầng 19 | Khó | BM | Máy Boltzmann | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=19) |
| Tầng 20 | Khó | RBM | Máy Boltzmann hạn chế | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=20) |
| Tầng 21 | Khó | DBN | Mạng niềm tin sâu | Mô hình dựa trên năng lượng và xác suất | [Mở](floors/?f=21) |
| Tầng 22 | Khó | DN | Mạng tích chập ngược | Mạng tích chập | [Mở](floors/?f=22) |
| Tầng 23 | Khó | DRN | Mạng dư sâu | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=23) |
| Tầng 24 | Khó | VAE | Autoencoder biến phân | Nhóm autoencoder | [Mở](floors/?f=24) |
| Tầng 25 | Khó | DCIGN | Mạng tích chập đồ họa ngược sâu | Mạng tích chập | [Mở](floors/?f=25) |
| Tầng 26 | Khó | GAN | Mạng đối nghịch sinh | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=26) |
| Tầng 27 | Khó | NTM | Máy Turing nơ-ron | Sinh và cấu trúc đặc biệt | [Mở](floors/?f=27) |

## Nhà phụ · Nối và tỉa · Giả thuyết vé số (`annex/`)

Đây là tòa nhà thấp bên phải tòa chính. Vào bằng nút cuối của NTM tầng 27 hoặc thang máy ở màn hình đầu.

- Tầng trên: lưới lớn đan dày 8 lớp
- ① Nối: CNN→LSTM (mô tả ảnh), mã hóa→giải mã (dịch), sinh↔phân biệt (GAN), xếp RBM (DBN)
- ② Xếp sâu: tín hiệu suy giảm qua từng lớp và đường tắt (tầng 23)
- ③ Số kết nối: số kết nối theo số lớp và độ rộng, so sánh tới GPT-3 bằng thanh số chữ số
- ④ Tỉa: ranh giới và tỉ lệ đúng khi cắt các kết nối nhỏ trong mạng đã học xong
- ⑤ Giả thuyết vé số: sau tỉa lặp, quay lại giá trị ban đầu θ₀ rồi học so với học với giá trị ngẫu nhiên mới

Số của ④·⑤ là giá trị của `annex/lt_data.js` được tạo bằng cách chạy `annex/lt.js` (dữ liệu hai đường xoắn, mạng 2-16-16-1, 304 kết nối) bằng node. Đã đưa kết quả của cả 3 hạt giống; bên giá trị ngẫu nhiên mới cũng hiển thị trung bình ba lần và từng giá trị. Bài báo gốc: Frankle & Carbin (ICLR 2019). Trang cũng ghi chú nghiên cứu sau (Frankle và cs., ICML 2020) cho rằng mạng lớn cần quay về giá trị đầu giai đoạn học sớm.

## Nội dung trong mỗi tầng

- Xem toàn bộ: tóm tắt ba dòng, công thức cốt lõi (thu gọn·mở rộng), 2 câu hỏi kiểm tra (nhấn để xem lời giải), nút tầng tiếp theo, tài liệu tham khảo tiêu biểu
- Sơ đồ tầng trên và năm khu vực bên dưới (① việc làm · ② so với tầng dưới · ③ bộ phận chính · ④ bảng đồ thị · ⑤ thí nghiệm)
- ⑥ Sơ đồ cấu trúc (chỉ tầng 13 RNN · 15 GRU · 16 LSTM): khu vực vẽ 3D nguyên lý hoạt động của nhóm hồi quy. Nút "Xem gần" phóng to từng phần.
  - RNN trải ra: một vòng = chuỗi trải theo thời gian (x₀…xₜ → h₀…hₜ)
  - Bên trong ô RNN: hₜ₋₁ + xₜ → tanh → hₜ
  - Bên trong ô LSTM: dải tế bào nhớ c, ba cổng σ (quên·nhận·xuất), ứng viên tanh, ×·+
  - 5 kiểu vào-ra: cấu trúc cơ bản, một-một, một-nhiều (mô tả ảnh), nhiều-một (phân tích cảm xúc), nhiều-nhiều (dịch), nhiều-nhiều đồng thời (phân loại khung video)
  - Hình tham khảo: Olah (2015) Understanding LSTM Networks, Karpathy (2015) The Unreasonable Effectiveness of RNNs, CS231n Lecture 10 (2017). Vẽ lại bằng 3D.
- Xem trình chiếu: nhấn "Xem trình chiếu" ở trên để ẩn phần giải thích và phóng to riêng 3D. Dùng phím ←/→ để chuyển khu vực, Esc để thoát. Thêm `&present=1` vào cuối địa chỉ (sảnh là `?present=1`) để mở ngay ở chế độ trình chiếu.

## Cấu trúc thư mục

```
.
├─ index.html          신경망 연구소 건물 (첫 화면: 건물 전체, 엘리베이터로 층 고르기)
├─ math_behind_ai/     로비
├─ floors/
│  ├─ index.html       층 페이지 하나 (주소 끝의 ?f=1 ~ ?f=27 로 층을 고름). 로비와 같은 구성: 상공의 설계도 + 구역 ①~⑤
│  ├─ data.js          층 순서·이름·설명·대사·구조 그림 명세 (건물 첫 화면도 같이 씀)
│  └─ demos.js         층별 실험 27개(⑤)와 구역 ①③④의 내용(EXTRA: 하는 일·핵심 부품·그래프 곡선)
├─ chars3d/lab3d.js    연구실 식구 3D 모델 (fruitfly-lab-expressions 사본)
└─ assets/             얼굴 그림
```

- 3D tải three.js 0.170 từ CDN.
- Bản gốc `chars3d/lab3d.js` là [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sửa bản gốc thì bản sao này cũng thay đổi.
- Khi đổi thứ tự hoặc văn bản các tầng, chỉ sửa `FLOORS` trong `floors/data.js` để đồng bộ cả màn hình đầu tòa nhà và trang tầng. Khi sửa thí nghiệm, tìm viết tắt của tầng đó (ví dụ `LSTM`) trong `floors/demos.js`.
- Mọi con số trong thí nghiệm được tính ngay trên trang. Các thí nghiệm đã đơn giản hóa có ghi chú bên dưới trên màn hình.

## Tham khảo sảnh

Cấu trúc tham khảo infographic "Mathematics Behind AI" (ML Tut). Cảnh 3D và văn bản giải thích được làm mới. Các con số trên màn hình là ví dụ minh họa khái niệm.

## Bản quyền

Tên và thiết lập nhân vật © Ahn Sangsun. Hình ảnh và mô hình không được dùng khi chưa có sự cho phép của chủ bản quyền.
