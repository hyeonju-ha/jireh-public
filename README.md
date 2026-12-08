<p align="center">
  <img src="docs/banner.png" alt="Yezi's Playground" width="100%">
</p>

# Jireh Quantum Structures Lab · 이레양자구조연구소

**Yezi's Playground** — reading the forces in a structure, and designing the shape you want.

Yezi's Playground is a MATLAB research platform for the analysis, shape control and optimisation of pin-jointed and cable structures. It analyses bar forces and deformations with the force method, and uses the results for shape control and design optimisation.

## Structural analysis and shape control

The force method is used to compute the bar forces in a structure, and to study how the shape changes when those forces are adjusted. Results from MATLAB are verified against OpenSees models.

## Design optimisation and quantum surrogates

Design alternatives are explored with metaheuristics and quadratic unconstrained binary optimisation (QUBO). We are also investigating whether quantum surrogate models that approximate the structural response can be used in design optimisation.

## Development and availability

The platform is being developed by Dr Hyeonju Ha at the Seismic Structures Laboratory, Department of Architectural Engineering, KOREATECH, and Jireh Quantum Structures Lab. The research code was written by Dr Ha personally, without AI. Claude, an AI coding tool, is now being used only to bring that existing code together into a single platform and to tidy it, so that researchers can go from analysis to shape control and optimisation in one place.

This repository contains only an introduction to the platform and how to use it. The core computational code is not public. It contains research that has not yet been published in journals, and it is still being revised and verified. We think that unverified code spreading early could lead to incorrect results being cited, and we also want to protect the originality of the research.

If you need the code for collaboration or validation, please contact the lab. After confirming the purpose and scope of use, we will invite you to the private repository or provide it as an executable. We plan to widen access as the related papers are published.

## About the name

"Jireh" (이레) comes from "The Lord Will Provide" (Jehovah-jireh) in Genesis 22:14. The name is a confession that every step of this research, from its beginning until now, has been grace that the Lord prepared in advance, and it carries our gratitude.

This platform keeps growing through hard work together with my coworkers. Have fun with structural research ^^

## Screenshots

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/screenshots/01_home.png" alt="Home and example gallery"><br>Home and example gallery</td>
    <td align="center" width="33%"><img src="docs/screenshots/02_results_contour.png" alt="Bar-force colour contour"><br>Bar-force colour contour</td>
    <td align="center" width="33%"><img src="docs/screenshots/03_optimisation.png" alt="Design optimisation convergence"><br>Design optimisation convergence</td>
  </tr>
</table>

---

## 한국어

# 이레양자구조연구소 · Jireh Quantum Structures Lab

**Yezi's Playground** — 구조의 힘을 읽고, 원하는 형상을 설계합니다

핀 접합 구조와 케이블 구조의 해석, 형상 제어, 최적화를 위한 MATLAB 연구 플랫폼입니다. 힘법을 바탕으로 부재력과 변형을 해석하고, 그 결과를 형상 제어와 설계 최적화에 활용합니다.

### 구조 해석과 형상 제어

힘법으로 구조물의 부재력을 계산하고, 부재력을 조절하면 형상이 어떻게 달라지는지 살펴봅니다. MATLAB 해석 결과는 OpenSees 모델과 비교해 검증합니다.

### 설계 최적화와 양자 대리모델

메타휴리스틱과 이차 비제약 이진 최적화(QUBO)로 설계 대안을 탐색합니다. 구조 응답을 근사하는 양자 대리모델을 설계 최적화에 쓸 수 있는지도 연구합니다.

### 개발 및 공개

한국기술교육대학교 건축공학과 내진구조연구실과 이레양자구조연구소의 하현주 박사가 개발하고 있습니다. 연구 코드는 하현주 박사가 AI 없이 직접 작성해 온 것이며, 지금은 AI 코딩 도구인 Claude의 도움을 받아 이 코드들을 하나의 플랫폼으로 통합하고 정리하고 있습니다. 연구자가 해석부터 형상 제어와 최적화까지 한 곳에서 이어서 수행할 수 있도록 하는 것이 목표입니다.

이 저장소에는 플랫폼 소개와 사용 방법만 올립니다. 핵심 계산 코드는 공개하지 않습니다. 아직 학술지에 발표하지 않은 연구 내용이 들어 있고, 지금도 계속 고치며 검증하고 있기 때문입니다. 검증이 덜 된 코드가 먼저 퍼지면 잘못된 결과가 인용될 수 있고, 연구의 독창성을 지키는 것도 중요하다고 판단했습니다.

공동 연구나 검증을 위해 코드가 필요하시면 연구실로 연락해 주세요. 목적과 사용 범위를 확인한 뒤 비공개 저장소에 초대하거나 실행 파일 형태로 드리겠습니다. 관련 논문이 발표되면 그에 맞춰 공개 범위를 넓혀 갈 예정입니다.

### 이름에 대하여

연구소 이름의 "이레(Jireh)"는 창세기 22장 14절의 "여호와 이레"에서 따왔습니다. "주님께서 준비하신다"라는 뜻입니다. 이 연구를 시작하고 이어 올 수 있었던 모든 과정이 주님께서 미리 준비해 주신 은혜였음을 고백하며, 감사하는 마음을 이 이름에 담았습니다.

이 플랫폼은 함께하는 코워커들과 열심히 연구하며 계속 키워 가고 있습니다. 즐거운 구조 연구를 하셨으면 좋겠습니다 ^^
