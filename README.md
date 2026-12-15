# 뽑기: 인형뽑기방 프로토타입

Unity · C# · 1인칭 게임

낮에는 인형을 뽑고, 밤에는 CCTV로 이상 현상을 확인하는 게임 프로토타입입니다.

## 구현에서 고민한 점

집게를 내린 뒤에는 닫기, 들어 올리기, 배출, 복귀의 순서를 지켜야 합니다. 동작 단계를 상태로 나눠 각 단계에서 어떤 입력과 센서 신호를 받아들이는지 코드와 테스트에서 함께 볼 수 있습니다.

## 코드 읽는 순서

[ClawStateMachine.cs](Assets/_Claw/Scripts/Runtime/ClawStateMachine.cs) → [Edit Mode 테스트](Assets/_Claw/Tests/EditMode/ClawStateMachineTests.cs).

## 구현 흐름

집게를 내릴 수 있는 상태에서만 입력을 받아 `RequestDrop`으로 다음 단계에 들어갑니다. 이후 `Tick`이 시간과 센서 상태로 단계를 진행합니다. 상태 전환 규칙은 Edit Mode 테스트에서 따로 읽을 수 있습니다.

## 실행·공개 범위

외부 모델과 소리 등이 빠진 코드·장면 공개본입니다. 테스트 소스는 포함했지만 이 공개본에서 Unity 전체 실행은 확인하지 않았습니다.

## 검증과 한계

애니메이션과 플레이 전체 검증은 공개된 Unity 테스트 소스와 별개입니다. 외부 모델과 사운드를 제외했습니다.

## 포트폴리오

[전체 프로젝트 목록](https://github.com/hws9093/project-portfolio)
