# Reddit 초안

추천 서브레딧 (하나씩 시간 간격을 두고):
- r/gamedesign — 디자인 고민 위주라 가장 잘 맞음. 텍스트 글로, 링크는 본문 끝에 한 번만.
- r/IndieDev — 이미지 갤러리로.
- r/Unity3D — 플레어(flair): Show-Off. "촬영 굴림이 전투 난수를 밀지 않게" 부분을 앞에 두면 반응이 좋음.

이미지(갤러리 순서): film-window.jpg → honey-flow.jpg → boss-telegraph.jpg
(이미지 안 글자는 한국어. 캡션에 영어 설명을 달 것)

---

## Title

The player only films the fight, never joins it. Here's how I tried to make "just filming" a real decision

## Body

I'm reworking my pixel-art shop / livestream sim. In the new design, the player is a shopkeeper-turned-producer: you teach your hero rules before the expedition, then on site **you only run the camera**. No attacking, no items, no rescues.

That raised an obvious problem: what does the player actually *do* during a fight? Watching is passive. Aiming the camera every second turns it into a different game.

What I landed on:

- **Pause-to-shoot window.** At certain moments (7 kinds for now: big enemy telegraph, counter, low-HP crisis, finisher...) combat pauses and you pick **Shoot / Skip / Camera off**. No timer on purpose. I want you to hesitate, not to test your reflexes.
- **The core dilemma.** When the hero is struggling, shooting pays a lot of views, while cutting the feed raises your bond with them. The game is about growing *with* your hero, not milking them, but the stream sells best when they suffer. I wanted the player to make that call personally.
- **Battery as a budget.** Shots per stream are limited. You can stock a spare battery in your shop and *sell it to the hero* to get more shots, so shop management feeds into filming.
- **Post-fight interview.** You pick 1 of 2–3 questions. "Tell chat about that close call" gets views but hurts their mental state, so the same dilemma comes back.

The technical lesson I liked most: **filming must never change the fight.** Combat draws from one seeded random sequence. If picking chat reactions for a shot pulled from the same sequence, every later combat roll would shift, and "I turned the camera off and my hero lost" would actually be true. Filming and interview rolls now peek at values without advancing the cursor, and a test runs the same fight on 4 seeds with different filming choices and checks the combat logs are identical.

Honest retro: I designed "combat pauses until you choose" while combat was turn-based. A week later I decided to switch to real-time combat, and how the pause window survives that is now an open question. If you've built "pause for a choice" moments inside real-time combat, I'd love to hear how you kept them from feeling disruptive.

Full devlog (Korean, with diagrams): https://ddkk0714.github.io/devlog/2026/12/12/revive-filming-dilemma/
