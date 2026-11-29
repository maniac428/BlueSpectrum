# Blue Spectrum v1.8 · SH-8057 FL

Windows 11에서 PC 재생 소리에 반응하는 좌·우 청색 스펙트럼 애널라이저입니다. Technics SH-8057의 두 표시창을 참고했습니다.

## 동작 예시 / Preview

![좌우 청색 스펙트럼 표시 예시 / Stereo spectrum display example](assets/preview-v1.8.png)

*합성 오디오로 만든 화면 예시입니다. 프로그램은 실행 중 PC 재생 소리를 실시간으로 분석합니다.*

## 실행 안내 / Quick start

### 설치 및 사용

1. Windows 11에서 [최신 릴리스](https://github.com/maniac428/BlueSpectrum/releases/latest)의 ZIP을 받습니다.
2. 압축을 풀고 `BlueSpectrum.exe`를 실행합니다. 별도 .NET 설치는 필요하지 않습니다.
3. PC에서 오디오를 재생합니다.

### Installation and usage

1. On Windows 11, download the ZIP from the [latest release](https://github.com/maniac428/BlueSpectrum/releases/latest).
2. Extract it and run `BlueSpectrum.exe`. The release includes the .NET runtime.
3. Play audio on your PC.

## 주요 기능

- 좌·우 독립 분석, 7개 주파수 대역과 전체 범위 표시
- PC 재생 소리만 읽으며, 녹음·마이크·클라우드 전송은 하지 않음
- 감상 모드로 시작하며 창 위치와 설정을 저장
- GPU 선택과 목표 30/60 FPS 설정
- 올블랙 화면, 촘촘한 청색 발광선 막대와 세로 기준점

## 조작

- **Esc**: 메뉴와 상태 영역 표시
- **우클릭**: 설정 및 종료 메뉴
- **Ctrl+M**: 감상 모드 전환 · **F11**: 전체 화면
- 표시창을 끌어 창을 옮기고 가장자리를 끌어 크기를 조절합니다.

왼쪽 ±12 눈금은 외형 재현용이며 PC 소리를 조절하지 않습니다. 오른쪽 0–36 눈금과 상승·하강 시간은 원기기에 맞춰 계측한 값이 아닙니다. 모노는 양쪽에 같은 신호를 표시하고 다채널은 전면 좌·우를 표시합니다.

소스 빌드 안내는 `build.ps1`에 있습니다. 제3자 구성 요소의 고지는 `THIRD-PARTY-NOTICES.md`와 `licenses/`에 있습니다. 앱 자체의 사용 허가 라이선스는 아직 지정하지 않았습니다.


---

<sub>검색어 · Search keywords<br>
한국어: PC 소리 시각화 · 윈도우 오디오 스펙트럼 분석기 · 스테레오 음악 시각화 · 테크닉스 SH-8057<br>
English: Windows audio spectrum analyzer · PC sound visualizer · stereo music visualization · Technics SH-8057</sub>
