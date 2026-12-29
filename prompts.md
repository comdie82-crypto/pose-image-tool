# 테스트에 쓴 프롬프트

모든 그림은 시드 42, 4스텝, cfg 1.0, 1024×1024로 만들었습니다.

## 공통 문장

모든 프롬프트 뒤에 자동으로 붙는, 참조 이미지의 자세를 따르라는 문장입니다.

```text
The person has exactly the same body pose as the skeleton in the reference image, with matching head, arm, hand and leg positions. Use the reference image only for the pose and do not draw the skeleton lines.
```

## 장면 프롬프트

### 우주비행사 (`astronaut`)

```text
An astronaut in a white space suit on the surface of the moon, realistic photography.
```

### 요리사 (`chef`)

```text
A chef in a white uniform in a busy restaurant kitchen, realistic photography.
```

## 그림별 조합

| 결과 | 포즈 사진 | 장면 프롬프트 |
|---|---|---|
| `samples/output_01.png` | `samples/pose_01.png` | 우주비행사 (`astronaut`) |
| `samples/output_02.png` | `samples/pose_02.png` | 우주비행사 (`astronaut`) |
| `samples/output_03.png` | `samples/pose_01.png` | 요리사 (`chef`) |
