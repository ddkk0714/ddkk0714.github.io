# Reddit 초안

추천 서브레딧 (하나씩 시간 간격을 두고):
- r/gamedesign — "촬영만 하는 플레이어 → 직접 싸우는 PD"로 바꾼 이유와 시뮬레이션으로 난이도를 본 이야기. 텍스트 글로, 링크는 본문 끝에 한 번만.
- r/gamedev — 같은 글. "히트스톱용 화면 시계 분리" 부분이 기술적으로 반응이 좋을 수 있음.
- r/PixelArt — 그림만 따로: scenes.jpg 한 장 + "paper-theatre layers for a dungeon crawler" 정도의 짧은 설명. 개발 일지 링크는 넣지 않는다(서브 규칙상 자기 홍보에 엄격함).

이미지(갤러리 순서): paper-layers.jpg → scenes.jpg
(이미지 안 글자는 한국어. 캡션에 영어 설명: "One cell = 5 stacked 352x288 layers (frame, props, walls, ceiling, floor)" / "Cave and windmill cells; offline composite, not an in-game capture")

---

## Title

I scrapped my "the player only films the fight" design a week after posting about it. Then 25,000 bot runs told me the game was too easy

## Body

Last week I posted about a design where the player in my pixel-art shop / livestream sim never fights: you only run the camera, and combat pauses so you can decide whether to film your struggling hero or cut the feed.

I dropped it. Combat moved to a Black Survival-style exchange of blows, and the player (the "producer") now fires attacks, skills and consumables on cooldown. Streaming shrank to a bottom bar: BGM, sound effects, and a limited "highlight clip" button. The pause window made sense in turn-based combat. In real-time-ish combat it just broke the flow, and a player who mostly watches is a player who mostly waits.

A few things I learned along the way:

**1. Hit-stop vs. determinism.** The game has a rule: same save + same inputs at the same ticks = same outcome. Freezing game time for hit-stop would shift rule ticks and input timing. So I split the clocks. Rules, inputs and cooldowns run on real time. Enemy animation, slashes, debris, damage numbers and HP bars run on a separate view clock, and only that one freezes. An input pressed during a freeze still hits the rules immediately; you just see it up to 0.28 s later. Transitions that cover the screen also pause rule ticks, so you can't get hit during an encounter wipe.

**2. Paper-theatre dungeon cells.** Instead of 3D, each grid cell is 5 stacked 352x288 layers (front frame, props, walls, ceiling, floor), all sharing one vanishing point, so corridors, forks and rooms can be chained in any order. Actors slot in between the props and the walls. 25 of the planned 105 background layers are done; the rest are code-drawn placeholders.

**3. A bot told me it was too easy.** I wrote an auto-player and ran the first quest 25,000 times (1,000 seeds x 5 characters x 5 stream concepts). Completion: 99.99%, 2 losses. The first quest is supposed to be easy, but a campaign sim showed quests 2–4 also had a 0% loss rate. I left quest 1 alone and scaled later quests' enemy HP/attack by x1.8 / x2.4 / x2.9 (provisional). Re-running 1,000 eight-day campaigns on the same seeds: loss rates went to 0–1.19% with fast inputs and 2.34–7.06% with slow inputs. Day 1 results were identical before and after, which confirmed quest 1 was untouched.

The same sims caught an economy bug: at 100 won = 1 gold, one stream's donations were worth more than 3x the quest reward. Now it's 300 won = 1 gold.

**What the bot doesn't tell me:** it plays one hero, never uses shop gear, extra potions or the campfire, so these numbers aren't human difficulty. One character's slow-input loss rate on quest 4 is 18%, and there's a 751 ms frame spike I still can't explain.

The design lesson for me: the mechanics from last week's post are gone, but the principles survived. "Presentation never changes outcomes" and "keep calculation separate from display" came straight back for hit-stop. I'm going to start writing those down before the mechanics.

Curious how others handle hit-stop in games that need deterministic replays: separate clocks like this, or something else?

Full devlog (Korean, with diagrams): https://ddkk0714.github.io/devlog/2026/12/13/revive-pd-takes-the-fight/
