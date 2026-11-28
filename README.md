# Attention Simulation

트랜스포머(Transformer)의 핵심인 주의(Attention) 메커니즘을 한국 학생들이 직관적으로 이해할 수 있도록 구현한 **8단계 인터랙티브 시뮬레이션(Explainer)** 입니다.

- **Live Site**: [https://roughkyo.github.io/attension_simul/](https://roughkyo.github.io/attension_simul/)
- **Repository**: [https://github.com/roughkyo/attension_simul](https://github.com/roughkyo/attension_simul)
- **GitHub Hub**: [roughkyo/home](https://github.com/roughkyo/home)

---

## 학습 단계 (8-Step Curriculum)

1. **인코더-디코더 구조**: 한국어 문장 토큰화 및 영어 디코더 토큰 매핑
2. **포지셔널 인코딩**: 일반 워드 임베딩과 사인·코사인 기반 위치 인코딩 비교
3. **멀티헤드 어텐션 시뮬레이션**: 문법·의미·위치·문맥 4개 헤드의 병렬 패턴 확인
4. **인코더 멀티헤드 셀프 어텐션**: 입력 단어 클릭 시 Score 1 / Score 2 헤드 연결선 시각화
5. **디코더 마스크드 셀프 어텐션**: `[START]` 및 미래 토큰(`-∞`) 마스킹 원리 확인
6. **인코더-디코더 크로스 어텐션**: 인코더와 디코더 토큰 간 교차 어텐션 히트맵 탐색
7. **학습 전·후 가중치 및 컨텍스트 벡터 변화**: 50 에폭 교차 엔트로피 기반 수렴 시뮬레이션 및 `C(context vector)` 비교
8. **학습 후 디코더 출력**: 정렬이 강화된 크로스 어텐션 그레이스케일 히트맵 확인

---

## 프로젝트 구조

- `index.html`: 8단계 어텐션 시뮬레이션 단일 페이지 애플리케이션
- `.gitignore`: Git 제외 목록

## 실행 방법

1. 저장소를 클론합니다.
   ```bash
   git clone https://github.com/roughkyo/attension_simul.git
   ```
2. `index.html`을 웹 브라우저에서 열거나 라이브 사이트([roughkyo.github.io/attension_simul](https://roughkyo.github.io/attension_simul/))에 접속합니다.

---

**Made by YangPhago** · 오류 및 개선 문의: `roughkyo@gmail.com`
