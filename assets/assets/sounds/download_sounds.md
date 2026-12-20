# 빠른 사운드 파일 다운로드 가이드

웹에서 사운드를 재생하려면 실제 사운드 파일이 필요합니다.

## 방법 1: 온라인 생성기 사용 (가장 빠름)

1. **Online Tone Generator** (https://onlinetonegenerator.com/) 방문
2. 다음 설정으로 간단한 비프음 생성:
   - **정답**: 800Hz, 0.2초, Sine wave
   - **오답**: 400Hz, 0.3초, Sine wave  
   - **클릭**: 1000Hz, 0.1초, Sine wave
   - **콤보**: 1200Hz, 0.4초, Sine wave
   - **게임오버**: 300Hz, 0.5초, Sine wave
3. 생성된 파일을 MP3로 저장하여 `assets/sounds/` 폴더에 배치

## 방법 2: 무료 사운드 다운로드

### Freesound.org (권장)

1. https://freesound.org/ 방문
2. 무료 계정 생성
3. 다음 키워드로 검색:
   - "correct" 또는 "success" - 정답 사운드
   - "wrong" 또는 "error" - 오답 사운드
   - "click" 또는 "button" - 클릭 사운드
   - "achievement" 또는 "level up" - 콤보 사운드
   - "game over" - 게임 종료 사운드
4. 짧고 가벼운 사운드 선택 (1초 이하 권장)
5. 다운로드 후 `assets/sounds/` 폴더에 배치

### Mixkit (계정 불필요)

1. https://mixkit.co/free-sound-effects/ 방문
2. "success", "error", "click" 등으로 검색
3. 다운로드 후 `assets/sounds/` 폴더에 배치

## 방법 3: 간단한 테스트용 (Python 스크립트)

Python이 설치되어 있다면 다음 스크립트로 간단한 사운드 생성 가능:

```python
from pydub import AudioSegment
from pydub.generators import Sine
import os

os.makedirs('assets/sounds', exist_ok=True)

# 정답 사운드 (800Hz, 0.2초)
correct = Sine(800).to_audio_segment(duration=200)
correct.export('assets/sounds/correct.mp3', format='mp3')

# 오답 사운드 (400Hz, 0.3초)
wrong = Sine(400).to_audio_segment(duration=300)
wrong.export('assets/sounds/wrong.mp3', format='mp3')

# 클릭 사운드 (1000Hz, 0.1초)
click = Sine(1000).to_audio_segment(duration=100)
click.export('assets/sounds/click.mp3', format='mp3')

# 콤보 사운드 (1200Hz, 0.4초)
combo = Sine(1200).to_audio_segment(duration=400)
combo.export('assets/sounds/combo.mp3', format='mp3')

# 게임오버 사운드 (300Hz, 0.5초)
game_over = Sine(300).to_audio_segment(duration=500)
game_over.export('assets/sounds/game_over.mp3', format='mp3')

print("사운드 파일 생성 완료!")
```

## 파일 이름 확인

다음 파일들이 `assets/sounds/` 폴더에 있어야 합니다:
- ✅ `correct.mp3`
- ✅ `wrong.mp3`
- ✅ `click.mp3`
- ✅ `combo.mp3`
- ✅ `game_over.mp3`

## 적용 방법

파일을 추가한 후:
```bash
flutter pub get
flutter run
```

또는 웹 빌드:
```bash
flutter build web --release
```

## 참고

- 파일이 없어도 데스크톱/모바일에서는 기본 시스템 사운드가 재생됩니다
- 웹에서는 실제 사운드 파일이 필요합니다
- 파일 크기는 각각 100KB 이하를 권장합니다
