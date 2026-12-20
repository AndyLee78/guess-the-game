# AI 사운드 생성 프롬프트 가이드

게임 초성 퀴즈에 맞는 사운드 효과를 AI로 생성하기 위한 프롬프트 모음입니다.

## 사용 가능한 AI 도구

- **Suno AI** (https://suno.ai/) - 음악 및 사운드 효과 생성
- **Udio** (https://www.udio.com/) - 음악 및 사운드 생성
- **ElevenLabs** (https://elevenlabs.io/) - 음성 및 사운드 생성
- **Mubert** (https://mubert.com/) - 음악 및 사운드 생성
- **AIVA** (https://www.aiva.ai/) - 음악 생성

---

## 1. 정답 사운드 (correct.mp3)

### 기본 프롬프트
```
Create a short, cheerful, and satisfying success sound effect for a quiz game. 
The sound should be:
- Duration: 0.2-0.3 seconds
- Tone: Bright, uplifting, positive
- Style: Electronic chime or bell sound
- Pitch: Medium to high (around 800-1000 Hz)
- Feeling: Celebration, achievement, correct answer
- No vocals, pure sound effect
- Format: MP3, 44.1kHz, mono or stereo
```

### 상세 프롬프트 (Suno/Udio)
```
Generate a short electronic success chime sound effect:
- Bright ascending tone (C5 to E5)
- Quick attack, short decay
- Slight reverb for depth
- Duration: 0.25 seconds
- Genre: Electronic, game sound effect
- Mood: Positive, rewarding, satisfying
- No background music, pure sound effect
```

### 대안 프롬프트
```
A short "ding!" sound like a correct answer notification:
- Crystal clear bell or chime
- Pleasant and non-intrusive
- Quick and snappy
- Makes you feel good about getting it right
- 0.2-0.3 seconds long
```

---

## 2. 오답 사운드 (wrong.mp3)

### 기본 프롬프트
```
Create a short, gentle error sound effect for a quiz game.
The sound should be:
- Duration: 0.3-0.4 seconds
- Tone: Lower pitch, soft disappointment
- Style: Soft buzz or gentle error tone
- Pitch: Low to medium (around 400-600 Hz)
- Feeling: Mild disappointment, but not harsh or annoying
- No vocals, pure sound effect
- Format: MP3, 44.1kHz, mono or stereo
```

### 상세 프롬프트 (Suno/Udio)
```
Generate a short gentle error sound effect:
- Descending tone (A3 to D3)
- Soft attack, gentle decay
- Muted, not harsh
- Duration: 0.35 seconds
- Genre: Electronic, game sound effect
- Mood: Disappointing but encouraging
- No background music, pure sound effect
```

### 대안 프롬프트
```
A soft "buzz" or "whoops" sound for wrong answers:
- Gentle and non-aggressive
- Lower pitch than success sound
- Not too harsh or scary
- Encouraging rather than punishing
- 0.3-0.4 seconds long
```

---

## 3. 클릭 사운드 (click.mp3)

### 기본 프롬프트
```
Create a short, crisp button click sound effect for a game interface.
The sound should be:
- Duration: 0.1-0.15 seconds
- Tone: Sharp, clean, precise
- Style: Digital click or tap sound
- Pitch: High (around 1000-1200 Hz)
- Feeling: Responsive, satisfying, tactile
- No vocals, pure sound effect
- Format: MP3, 44.1kHz, mono or stereo
```

### 상세 프롬프트 (Suno/Udio)
```
Generate a short crisp button click sound:
- Sharp attack, quick decay
- High frequency click (around 1200 Hz)
- Clean digital sound
- Duration: 0.1 seconds
- Genre: UI sound effect, digital
- Mood: Responsive, satisfying
- No background music, pure sound effect
```

### 대안 프롬프트
```
A quick "tick" or "click" sound for button presses:
- Very short and snappy
- High-pitched but pleasant
- Makes the interface feel responsive
- Like a mechanical keyboard key press
- 0.1 seconds long
```

---

## 4. 콤보 달성 사운드 (combo.mp3)

### 기본 프롬프트
```
Create an exciting, celebratory sound effect for achieving a combo milestone in a quiz game.
The sound should be:
- Duration: 0.4-0.6 seconds
- Tone: Energetic, triumphant, ascending
- Style: Fanfare or achievement sound
- Pitch: Ascending from medium to high (500-1200 Hz)
- Feeling: Achievement, celebration, excitement
- Can include multiple tones or a short melody
- Format: MP3, 44.1kHz, mono or stereo
```

### 상세 프롬프트 (Suno/Udio)
```
Generate a short achievement fanfare sound:
- Ascending melody (C4-C5-E5-G5)
- Bright and energetic
- Quick build-up, satisfying resolution
- Duration: 0.5 seconds
- Genre: Game sound effect, fanfare
- Mood: Triumphant, celebratory, exciting
- Can have multiple tones but keep it short
```

### 대안 프롬프트
```
A short "fanfare" or "level up" sound for combo achievements:
- Multiple ascending tones
- Energetic and exciting
- Makes you feel accomplished
- Like unlocking an achievement
- 0.4-0.6 seconds long
```

---

## 5. 게임 종료 사운드 (game_over.mp3)

### 기본 프롬프트
```
Create a gentle, conclusive sound effect for game over in a quiz game.
The sound should be:
- Duration: 0.5-0.7 seconds
- Tone: Lower pitch, final, conclusive
- Style: Soft ending tone or gentle conclusion
- Pitch: Low to medium (around 300-500 Hz)
- Feeling: Final, conclusive, but not harsh or sad
- No vocals, pure sound effect
- Format: MP3, 44.1kHz, mono or stereo
```

### 상세 프롬프트 (Suno/Udio)
```
Generate a short game over sound effect:
- Descending tone (E4 to C3)
- Soft attack, gentle fade out
- Conclusive but not depressing
- Duration: 0.6 seconds
- Genre: Game sound effect
- Mood: Final, conclusive, gentle
- No background music, pure sound effect
```

### 대안 프롬프트
```
A gentle "game over" sound:
- Lower pitch, conclusive
- Not too sad or harsh
- Signals the end of the game
- Encouraging for next try
- 0.5-0.7 seconds long
```

---

## 통합 프롬프트 (한 번에 모든 사운드 요청)

```
Create 5 short sound effects for a quiz game:

1. Correct Answer Sound (0.2-0.3s):
   - Bright, cheerful chime
   - High pitch (800-1000 Hz)
   - Positive and rewarding

2. Wrong Answer Sound (0.3-0.4s):
   - Gentle error tone
   - Lower pitch (400-600 Hz)
   - Soft disappointment

3. Button Click Sound (0.1s):
   - Crisp, sharp click
   - High pitch (1000-1200 Hz)
   - Responsive and satisfying

4. Combo Achievement Sound (0.4-0.6s):
   - Energetic fanfare
   - Ascending melody
   - Celebratory and exciting

5. Game Over Sound (0.5-0.7s):
   - Gentle conclusion tone
   - Lower pitch (300-500 Hz)
   - Final but not harsh

All sounds should be:
- Pure sound effects (no background music)
- MP3 format, 44.1kHz
- Short and non-intrusive
- Suitable for a casual quiz game
- Professional quality
```

---

## 추가 팁

### Suno AI 사용 시
- "Instrumental" 옵션 선택
- "Sound Effect" 또는 "Game Music" 태그 사용
- Duration을 짧게 설정 (최대 30초지만 우리는 1초 이하 필요)

### Udio 사용 시
- "Sound Effect" 태그 사용
- BPM은 중요하지 않음 (짧은 사운드이므로)
- "No vocals" 명시

### 일반적인 조정 사항
- 생성된 사운드가 너무 길면: "Make it shorter, under 0.5 seconds"
- 너무 크거나 작으면: "Adjust volume to medium level"
- 피치 조정: "Make it higher/lower pitched"
- 톤 조정: "Make it brighter/softer"

---

## 사운드 파일 사양 요약

| 파일명 | 길이 | 피치 | 느낌 | 용도 |
|--------|------|------|------|------|
| correct.mp3 | 0.2-0.3초 | 높음 (800-1000Hz) | 긍정적, 보상 | 정답 시 |
| wrong.mp3 | 0.3-0.4초 | 낮음 (400-600Hz) | 부드러운 실망 | 오답 시 |
| click.mp3 | 0.1초 | 매우 높음 (1000-1200Hz) | 반응적, 만족스러움 | 버튼 클릭 |
| combo.mp3 | 0.4-0.6초 | 중-높음 (500-1200Hz) | 성취, 축하 | 콤보 달성 |
| game_over.mp3 | 0.5-0.7초 | 낮음 (300-500Hz) | 결론적, 부드러움 | 게임 종료 |

---

## 생성 후 확인 사항

1. ✅ 파일 크기가 각각 100KB 이하인지 확인
2. ✅ 재생 시간이 적절한지 확인
3. ✅ 볼륨이 너무 크지 않은지 확인 (게임에서 조절 가능)
4. ✅ 모든 플랫폼에서 재생되는지 테스트
5. ✅ 파일명이 정확한지 확인 (소문자, .mp3 확장자)

---

## 대안: 온라인 사운드 생성기

AI 도구가 없을 경우:
- **Online Tone Generator**: https://onlinetonegenerator.com/
- **Bfxr**: https://www.bfxr.net/ (게임 사운드 효과 생성기)
- **ChipTone**: https://sfbgames.itch.io/chiptone (레트로 게임 사운드)

이 도구들도 위의 프롬프트를 참고하여 설정할 수 있습니다.
