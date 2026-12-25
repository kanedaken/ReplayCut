# ReplayCut

**Kaneda Ken** · Windows 10/11 x64 · 한국어

Steam에서 잘라 둔 게임 클립을 MP4로 저장합니다. 스마트 복사는 키프레임 사이에서 잘린 부분만 인코딩하고 나머지 영상은 원본 화질로 유지합니다.

## 시작하기

1. [ReplayCut.exe 다운로드](https://github.com/kanedaken/ReplayCut/releases/download/v0.4.0/ReplayCut.exe) 후 실행하세요. [SHA-256 확인용 파일](https://github.com/kanedaken/ReplayCut/releases/download/v0.4.0/SHA256SUMS.txt)도 제공합니다.
2. **FFmpeg 설치**가 보이면 버튼을 누르세요. GyanD의 [FFmpeg Windows 빌드](https://github.com/GyanD/codexffmpeg/releases/tag/9.1)를 내려받고 SHA-256을 확인합니다. 이 과정에 인터넷 연결과 약 350MB의 여유 공간이 필요합니다.
3. Steam에서 클립을 저장하고 ReplayCut에서 **새로 고침**을 누르세요. 목록이 비어 있다면 **녹화 폴더 선택**에서 Steam 설정의 녹화 위치를 지정하세요.
4. **저장한 클립만 보기**에서 영상을 선택하고 **MP4 내보내기**를 누르세요. Steam에서 지정한 시작과 끝이 적용됩니다.

## 어떤 방식을 선택할까요?

- **스마트 복사**는 원본 코덱을 유지합니다. 완전한 키프레임 구간이 없는 짧은 클립은 전체를 인코딩합니다.
- **원본 복사**는 배경 녹화 한 세션 전체를 저장합니다.
- **HEVC · AV1 · H.264**는 선택 구간 전체를 다시 인코딩합니다. 용량을 줄이거나 세션 중간에 해상도가 달라지거나 녹화 공백이 있을 때 사용하세요.

앱이 인코더를 시험하고 사용 가능한 조합을 표시합니다. HEVC와 AV1은 지원되는 NVIDIA GPU의 NVENC 개수에 맞춰 자동 분할합니다. 인코딩은 SDR 영상용입니다. 녹화 폴더와 출력 파일은 PC에서 처리하며 외부로 전송하지 않습니다.

설정과 앱에서 설치한 FFmpeg는 `%LOCALAPPDATA%\ReplayCut`에 저장됩니다. 앱을 제거하려면 실행 파일과 이 폴더를 지우세요. 직접 설치한 FFmpeg와 내보낸 영상은 별도입니다.

© Kaneda Ken. Valve와 제휴 관계가 없는 개인 프로젝트입니다.
