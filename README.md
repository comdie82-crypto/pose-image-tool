# 원하는 포즈로 이미지 만드는 도구

사람 사진에서 자세를 뽑아, 같은 자세를 한 다른 인물 그림을 만드는 Colab 튜토리얼 노트입니다.

| 포즈 사진 | 결과 |
|---|---|
| <img src="samples/pose_01.png" width="300" alt="요가 자세 사진"> | <img src="samples/output_01.png" width="300" alt="요가 자세를 한 우주비행사"> |
| <img src="samples/pose_02.png" width="300" alt="한 손을 든 사진"> | <img src="samples/output_02.png" width="300" alt="한 손을 든 우주비행사"> |

## 도구 설명

1. OpenPose로 사람 사진에서 관절을 찾아 뼈대 그림을 만듭니다.
2. 뼈대 그림을 FLUX.2-klein 4B에 참조 이미지로 넣습니다.
3. 프롬프트에 적은 인물과 장면을 같은 자세로 그립니다.

ControlNet은 쓰지 않고, ComfyUI의 `ReferenceLatent`로 뼈대 그림을 참조합니다.

## 사용법

1. `pose_tool.ipynb`를 Colab에서 열고 런타임을 T4 GPU로 바꿉니다.
2. `samples/pose_01.png`와 `samples/pose_02.png`를 Colab의 `/content` 폴더에 올립니다.
3. 셀을 위에서부터 차례로 실행합니다. 처음에는 모델 파일 약 11GB를 내려받습니다.
4. 결과는 Colab의 `/content/out_pose/날짜_시각` 폴더에 저장됩니다. 연결이 끊기면 사라지니 내려받아 둡니다.

다른 사진이나 장면을 쓰려면 4번 셀의 `POSES`와 `PROMPTS`를 바꿉니다.

## 테스트 결과

| 결과 | 포즈 | 프롬프트 | 관찰 |
|---|---|---|---|
| `output_01.png` | 요가 자세 | 우주비행사 | 사진과 같은 자세로 나왔습니다 |
| `output_02.png` | 한 손을 든 자세 | 우주비행사 | 배경은 `output_01`과 같고 자세만 사진대로 바뀌었습니다 |
| `output_03.png` | 요가 자세 | 요리사 | 자세는 `output_01`과 같고 배경과 의상이 바뀌었습니다 |

사용한 프롬프트는 [prompts.md](prompts.md)에 있습니다.

## 한계

- 손 모양까지는 따라 하지 못했습니다. `pose_02.png`에서는 든 손을 활짝 폈지만 `output_02.png`에서는 주먹을 쥐고 있습니다.
- 두 가지 포즈와 두 가지 프롬프트로만 시험했습니다.

## 사용한 것

- 포즈 사진: Google Gemini로 만든 가상의 인물 (실제 사람이 아닙니다)
- 이미지 모델: FLUX.2-klein 4B (GGUF Q4_K_M)
- 포즈 추출: controlnet-aux의 OpenposeDetector
- 실행 환경: Google Colab T4 GPU, ComfyUI
