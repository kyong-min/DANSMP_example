# DANSMP 실행 가이드

주가 등락 예측 모델입니다. 아래 순서대로 따라하면 실행할 수 있습니다.

---

## 1. 사전 준비

**Python**이 설치되어 있어야 합니다. 없다면 [Anaconda](https://www.anaconda.com/download) 설치를 권장합니다.

---

## 2. 필요한 패키지 설치

명령 프롬프트(CMD)를 열고 아래 명령어를 붙여넣고 Enter를 누릅니다.

```
pip install torch torch-geometric scipy scikit-learn
```

---

## 3. 폴더로 이동

이 프로젝트 폴더 경로로 이동합니다. 예시:

```
cd C:\Users\본인이름\Desktop\DANSMP
```

---

## 4. 실행

### 테스트 실행 (빠름, 2 에포크만)

```
python main1.py --max-epoch 2
```

### 정식 실행 (느림, 400 에포크)

```
python main1.py
```

---

## 5. 실행 중 출력 예시

```
cpu
loading dataset
epoch0, train_loss0.6942, eval_auc0.5095, eval_acc0.5468, test_auc0.5238, test_acc0.5255
epoch1, train_loss0.6917, eval_auc0.5102, eval_acc0.5192, test_auc0.5203, test_acc0.5266
```

- `train_loss`: 낮을수록 학습이 잘 되고 있다는 의미
- `eval_auc` / `test_auc`: 높을수록 예측 성능이 좋음 (최대 1.0)
- 학습된 모델은 `SavedModels/` 폴더에 자동 저장됩니다.

---

## 참고

- GPU(CUDA)가 있으면 자동으로 GPU를 사용하고, 없으면 CPU로 실행됩니다.
- 노트북 CPU 환경에서 400 에포크 전체 학습은 수 시간이 걸릴 수 있습니다.
