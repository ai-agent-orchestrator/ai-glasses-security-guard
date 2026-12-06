# Little Guardians

`index.html`에서 검도·어르신·대표님·하트 인사 펭귄, 황금 루미, Star 티저 두 안을 볼 수 있습니다. 하트 인사 펭귄은 왕관 없이 위로 풍성한 갈색 머리와 오른쪽 머릿결 안에 꽂은 작은 꽃 하나를 달고 큰 분홍 하트 소품을 건넵니다. 풍선형 경량 펭귄은 제외했습니다. 음성은 버튼을 눌러 재생합니다.

| 파일 | 내용 |
| --- | --- |
| `penguin-heart-greeting-voice.mp4` | 왕관 없이 위로 풍성한 갈색 머리와 오른쪽 머릿결 안에 꽂은 작은 꽃을 단 여자 펭귄이 큰 분홍 하트를 건네며 “주인님, 사랑합니다. 오늘도 즐거운 하루 되세요.” 한국어 음성 |
| `penguin-original-kendo-voice.mp4` | 승인된 검도 원안 그대로. 큰 마지막 문구와 영어 음성 May the Force be with you. |
| `penguin-elder-greeting-voice.mp4` | 같은 픽셀 캐릭터가 무기 없이 두 손을 모아 몸을 숙이고 “어르신, 안녕하세요. 식사는 하셨어요?” |
| `penguin-director-greeting-v2.mp4` | 대표님께 인사 v2. 같은 동작에 글씨만 “대표님, 안녕하세요. 오늘은 무슨 일을 도와드릴까요?”로 변경. 무음 |
| `lumi-golden-greetings.mp4` | 황금 루미의 “오늘도 좋은 하루 되세요.” / “화이팅!” |
| `star-excerpt.mp4` | 기존 Star 장면과 마지막 Lights will guide u home. |
| `story-unfolding.mp4` | Your story is still unfolding. 뒤 Light will guide you home. |

펭귄은 방패와 말풍선 없이 아래쪽에 큰 자막을 표시합니다. 인사 버전은 검도 없습니다. PNG는 정지 이미지, WebP는 투명 배경 애니메이션, SVG는 이미지와 CSS 동작을 묶은 파일입니다. SVG에는 음성이 없고 MP4에는 음성이 포함됩니다.

대표님께 인사 v2는 글씨만 변경한 무음 MP4입니다. 어르신 버전의 한국어 음성은 원본에 그대로 보존했습니다. v2는 원본과 동일한 캐릭터 이미지 및 동작 타이밍을 사용하며, 긴 마지막 문장은 두 줄로 크게 표시합니다.

픽셀 디테일을 보존한 펭귄 SVG는 검도 약 380KiB, 인사 약 290KiB입니다. 음성 MP4는 각각 약 153KiB, 132KiB입니다. 루미 SVG는 약 3KB, 기존 장면을 재사용한 티저 HTML은 각각 약 9KB입니다.

```html
<img src="penguin-elder-greeting.svg" width="160" height="204" alt="어르신께 공손히 인사하는 왕관 펭귄">
```

`*.webm`은 작은 Opus 음성, `*.wav`는 호환용 음성입니다. 인사에서는 첫 문장을 0.85초, 식사 안부를 5.6초에 재생합니다. 미리보기에는 TTS 음성이 포함됩니다. 외부 라이브러리와 인터넷 없이 실행할 수 있습니다.

브라우저에서 모바일 레이아웃과 음성, 동작 줄이기를 확인했습니다. 실제 안경 하드웨어 성능은 아직 측정하지 않았습니다. 검증 결과는 `validation.json`, 파일 크기는 `manifest.json`에 기록합니다.

색감과 기존 장면: [Karmic Resonance](https://ai-agent-orchestrator.github.io/karmic-resonance/). 생성 도구와 프롬프트는 `PROMPTS.txt`에 기록했습니다.
