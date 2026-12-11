<div align="center">

<img src="docs/images/readme-banner.svg" alt="Tiny Transformer - 가장 작은 Transformer로 셀프 어텐션의 흐름을 익히는 실습" width="100%">

어휘 12개 · 문장 길이 4 · 임베딩 16차원의 <b>아주 작은 Transformer 분류기</b>로<br>
임베딩 → <b>멀티헤드 셀프 어텐션</b> → 피드포워드의 흐름을 직접 따라가 보는 LLM 실습

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-tiny--transformer--safetensors-5458c9?style=for-the-badge)](https://huggingface.co/bgy030448/tiny-transformer-safetensors)
[![설정 파일](https://img.shields.io/badge/설정-config.json-555555?style=for-the-badge)](config.json)

[🧩 모델 구조](#architecture) · [📁 저장소 구성](#structure) · [📌 진행 상태](#status)

</div>

<br>

<a name="architecture"></a>
<h2 align="center">🧩 모델 구조</h2>

<p align="center">
  <img src="docs/images/readme-architecture.png" alt="모델 구조: 입력 토큰(길이 4) → 토큰 임베딩(12×16) → 멀티헤드 셀프 어텐션(2 heads × 8차원) → 피드포워드(16→32→16) → 분류 출력, 하이퍼파라미터와 어휘 12개" width="100%">
</p>

<details>
<summary><b>설정값 설명 보기</b></summary>

<br>

> 값은 모두 [`config.json`](config.json)에서 가져왔다.

| 키 | 값 | 의미 |
|---|---:|---|
| `architectures` | `TransformerClassifier` | 문장을 입력받아 분류하는 Transformer |
| `vocab_size` | 12 | `<PAD>`를 포함한 어휘 수 |
| `seq_len` | 4 | 한 문장의 토큰 수. 짧은 문장은 `<PAD>`(0)로 채운다 |
| `d_model` | 16 | 토큰 하나를 나타내는 벡터 차원 |
| `num_heads` | 2 | 어텐션 헤드 수. 헤드 하나는 16 ÷ 2 = 8차원을 맡는다 |
| `ffn_dim` | 32 | 피드포워드 층의 은닉 차원(16 → 32 → 16) |

- 어휘는 영화 리뷰 문장에 쓰는 기본 단어(`i`, `this`, `movie`, `film`, `is`)와 긍정 표현(`love`, `great`, `liked`), 부정 표현(`hate`, `bad`, `disliked`)으로 이뤄져 있다.
- 예를 들어 `i love this movie`는 `[1, 2, 3, 4]`, `this film is bad`는 `[3, 8, 5, 10]`이 된다.
- 차원을 일부러 작게 잡아, 어텐션 가중치와 중간 벡터를 손으로 따라가며 확인할 수 있게 했다.

</details>

<br>

<a name="structure"></a>
<h2 align="center">📁 저장소 구성</h2>

<p align="center">코드와 설정은 <b>GitHub</b>에, 무거운 가중치 파일은 <b>Hugging Face</b>에 나눠 둡니다.</p>

<div align="center">

| 위치 | 파일 | 내용 |
|---|---|---|
| GitHub | [`config.json`](config.json) | 모델 구조·하이퍼파라미터·어휘 |
| GitHub | [`train.py`](train.py) | 학습 스크립트 |
| Hugging Face | [`model.safetensors`](https://huggingface.co/bgy030448/tiny-transformer-safetensors) | 학습한 가중치 |

</div>

<p align="center"><code>.gitignore</code>에서 <code>*.safetensors</code>, <code>*.h5</code>, <code>*.zip</code>, <code>.env</code>를 제외해 가중치와 비밀값이 GitHub에 올라가지 않게 했습니다.</p>

<br>

<a name="status"></a>
<h2 align="center">📌 진행 상태</h2>

<div align="center">

| 단계 | 상태 |
|---|---|
| 모델 구조·하이퍼파라미터·어휘 정의 (`config.json`) | ✅ 완료 |
| 가중치 보관용 Hugging Face 저장소 생성 | ✅ 완료 |
| 학습 스크립트 작성 (`train.py`) | ⏳ 진행 예정 |
| 학습 가중치 업로드 (`model.safetensors`) | ⏳ 진행 예정 |

</div>
