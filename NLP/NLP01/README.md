# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 주재윤
- 리뷰어 : 윤우진


# PRT(Peer Review Template)
- [x]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 문제에서 요구하는 최종 결과물이 첨부되었는지 확인
        - 중요! 해당 조건을 만족하는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 루브릭 1 (SentencePiece): 결측·중복·길이 정제 (train 140,406 / test 47,160) → unigram 8,000 학습 → `sp_tokenize()` → 인코딩·디코딩 확인
    - 루브릭 2 (분류 모델): `Embedding → LSTM → 평균 → Linear`, loss 0.516 → 0.280 → **test accuracy 84.98%** (기준 80% 통과)
    - 루브릭 3 (비교): unigram 84.98% · Mecab 85.93% · BPE 84.86% + 막대그래프

- [ ]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
    - 해당 코드 블럭을 왜 핵심적이라고 생각하는지 확인
    - 해당 코드 블럭에 doc string/annotation이 달려 있는지 확인
    - 해당 코드의 기능, 존재 이유, 작동 원리 등을 기술했는지 확인
    - 주석을 보고 코드 이해가 잘 되었는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 단계마다 제목과 한두 줄 설명이 있어 흐름 파악이 쉬움
    - 10번의 `Embedding(64) -> LSTM(64) -> 평균 풀링 -> Linear(1)` 한 줄로 모델 구조가 바로 보임
    - 다만 핵심 함수 `sp_tokenize()`·`train_model()`·`Net` 에는 docstring·주석이 없음

- [x]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**
    - 문제 원인 및 해결 과정을 잘 기록하였는지 확인
    - 프로젝트 평가 기준에 더해 추가적으로 수행한 나만의 시도,
    실험이 기록되어 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 좋았던 시도
        - 토크나이저 3가지를 같은 모델·같은 `train_model()` 로 비교
        - `SampleEncodeAsPieces()` 로 같은 문장이 매번 다르게 나뉘는 것까지 확인
    - 함께 생각해 볼 점 (같은 조건으로 다시 돌려 본 결과)
        - BPE 셀이 같은 이름 `korean_spm` 으로 저장해 unigram 모델을 덮어씀 → BPE 뒤에 다시 실행된 8번 셀 출력이 BPE 결과와 똑같음 (`acc1` 은 영향 없음, 코드 개선 1)
        - Mecab 사전은 크기 제한이 없고 SentencePiece 는 8,000 → 크기를 맞추면 더 공정한 비교

- [ ]  **4. 회고를 잘 작성했나요?**
    - 주어진 문제를 해결하는 완성된 코드 내지 프로젝트 결과물에 대해
    배운점과 아쉬운점, 느낀점 등이 기록되어 있는지 확인
    - 전체 코드 실행 플로우를 그래프로 그려서 이해를 돕고 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 회고와 실행 흐름 그래프가 없음
    - 토크나이저 비교 결과의 해석과 배운 점을 노트북 끝에 짧게 정리하면 좋은 회고가 될 것 같음

- [x]  **5. 코드가 간결하고 효율적인가요?**
    - 파이썬 스타일 가이드 (PEP8) 를 준수하였는지 확인
    - 코드 중복을 최소화하고 범용적으로 사용할 수 있도록 함수화/모듈화했는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - `train_model()`·`sp_tokenize()` 를 토크나이저 3가지에 그대로 다시 쓴 점이 좋음
    - import 중복, 쓰지 않는 `import os` → 한 셀에 모으기
    - train·test 정제 코드가 똑같이 두 번 나옴 → 함수 하나로 묶기
    - 임시 파일 이름 `korean-english-park.train.ko.temp` → 예: `nsmc_train.temp`

# 회고(참고 링크 및 코드 개선)

**리뷰어 회고**

- LSTM 출력을 평균 내서 단어 순서까지 반영한 구조가 좋아 보였음
- 같은 파일 이름으로 저장하면 앞의 결과가 조용히 덮어써질 수 있다는 것을 배움

**참고 링크**

- [SentencePiece 학습 옵션](https://github.com/google/sentencepiece/blob/master/doc/options.md): `--model_prefix` (코드 개선 1)

**코드 개선 1. BPE 모델 파일 이름 나누기 (11번)**

- 확인: BPE 학습 뒤에도 `korean_spm.model` 그대로, 두 사전 모두 8,000개
- `sp_tokenize()` 는 vocab 경로를 인자로 받게 (바뀐 줄만)

```python
def sp_tokenize(s, corpus, vocab_path='./korean_spm.vocab'):
    ...
    with open(vocab_path, 'r') as f:
        vocab = f.readlines()
    ...
```

```python
spm.SentencePieceTrainer.Train(
    '--input={} --model_prefix=korean_spm_bpe --vocab_size=8000 '
    '--model_type=bpe'.format(temp_file)
)
s2 = spm.SentencePieceProcessor()
s2.Load('korean_spm_bpe.model')

bpe_vocab = './korean_spm_bpe.vocab'
X_tr_b, w_b, _ = sp_tokenize(s2, list(train_df['document']), bpe_vocab)
X_te_b, _, _ = sp_tokenize(s2, list(test_df['document']), bpe_vocab)
```
