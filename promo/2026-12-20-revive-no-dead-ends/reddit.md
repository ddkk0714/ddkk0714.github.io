# Reddit 초안

추천 서브레딧 (하나씩 시간 간격을 두고):
- r/gamedesign — 막다른 길을 없애고 "갈라졌다 합류하는 곁길 + 정보 숨김"으로 바꾼 이야기. 텍스트 글로, 링크는 본문 끝에 한 번만.
- r/roguelikedev — 같은 글. 층 생성 규칙(본길 + 같은 길이의 곁길)과 시뮬레이션으로 난이도를 다시 잰 부분이 잘 맞는다. 토요일 "Sharing Saturday" 스레드에 댓글로 올리는 것도 방법.
- r/PixelArt — 그림만 따로: twotone.jpg 한 장 + "stippled art + Bayer dither = noise, so I only remapped brightness" 정도의 짧은 설명. 개발 일지 링크는 넣지 않는다(서브 규칙상 자기 홍보에 엄격함).

이미지(갤러리 순서): lanes.jpg → parry.jpg → twotone.jpg
(이미지 안 글자는 한국어. 캡션에 영어 설명: "Before: dead ends and backtracking. Now: one road forward, side paths split and rejoin, the untaken side closes (diagram, not a screenshot)" / "Boss parry: a cursor sweeps once during the telegraph; press E inside the zone (diagram)" / "Original colour → two tones + Bayer dither → two tones without dither (offline composite using the game's mapping rules)")

---

## Title

I removed every dead end from my dungeon, and hid which side of each fork is dangerous. Then my difficulty numbers moved on their own

## Body

My pixel-art game is a shop / livestream sim where you go into a dungeon with a hero and run the stream while directing the fights. The dungeon is a grid of cells: one action and one step per turn, and you only see the cell next to you.

Last week, a floor could hit dead ends, and you'd pick left or right and backtrack when it was wrong. I replaced that with a stricter structure:

- A floor is **one main road going forward**.
- On it there are 2–3 **forks**. Each fork splits into a left and right side path of the **same length** (1–3 cells), and both rejoin the road.
- Picking one side **closes the other** for that floor. No turning, no dead ends, no backtracking.
- One side is riskier (more fights, an item at the end), the other is quiet. Which is which is rolled per fork, and **the game doesn't tell you**. The only clue is your one-cell sight.

All of these numbers are provisional.

A few things I learned:

**1. Equal-length sides.** Both sides of a fork are the same length, so distance never decides the choice. What's left is the risk you can't see.

**2. Layout alone changed difficulty.** I keep an auto-player campaign sim around (seeds 1–50, 5 characters, fast and slow inputs). After switching to forks, without touching any enemy stats, quest 4's slow-input loss rate went from 7.06% to 11.03%. I lowered that quest's enemy multiplier from x2.9 to x2.8. Slow-input loss rates for quests 2/3/4 are now 1.19% / 1.57% / 1.96%; fast input is 0% / 0% / 0.4%. Quests 2 and 3 also dropped compared to last week, and I haven't checked why yet.

**3. Parry needed timing, not just a button.** The defense skill became a parry that only works during a boss telegraph. The first version accepted any press during the telegraph, so the right move was just "press E as soon as it shows". Now a cursor sweeps once across a timing bar, and only a press inside the marked zone cancels the blow and staggers the boss.

**4. Don't dither art that's already stippled.** I reduced the expedition view to two tones (ink and bone, with strong reds kept as an accent). My first pass used a 4x4 Bayer dither, but the art is already hand-stippled, so the ceiling and walls broke into noise. Now it only remaps brightness onto the ink-to-bone ramp.

I also tried a black curtain wipe for screen transitions, looked at it, and reverted to the old signal-static wipe the same day. I wrote "tried and reverted" into the design doc so the idea doesn't come back without a reason.

For people who've built fork-based levels: do you show players anything about each branch, or is a blind choice more fun in your experience?

Full devlog (Korean, with diagrams): https://ddkk0714.github.io/devlog/2026/12/20/revive-no-dead-ends/
