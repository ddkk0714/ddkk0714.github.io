# Reddit 초안

추천 서브레딧 (하나씩 시간 간격을 두고):
- r/Unity3D — 플레어(flair): Show-Off
- r/IndieDev
- r/gamedev — 홍보 규칙이 엄격함. 이미지 없이 텍스트 글로, 링크는 빼거나 댓글로만.

이미지(갤러리 순서): x-compare.jpg → diff-boxes.jpg → live.jpg

---

## Title

I ported my web game to Unity and diffed every screen against the original on a 24px grid — here's what was "slightly off"

## Body

I made a dark-fantasy pixel shop / livestream sim in a week for a game jam (Phaser + TypeScript), and I'm now porting it to Unity 6. My rule was: no redesigns during the port, just the same game.

Side-by-side it *looked* the same, but it didn't *feel* the same. So instead of eyeballing:

- **Rules:** I ran the original TypeScript core and the new C# core on the same inputs. 480 state transitions, 942 broadcast steps and 41,400 dialogue picks all matched.
- **Screens:** when capturing the web version I save the full game + UI state to JSON, then Unity loads that exact state and captures the same moment. Animated scenes are stepped at 60Hz on a shared virtual clock.
- **Diffing:** whole-frame % is misleading (a mostly-black screen scores 99% even if a button label is wrong), so I split frames into 24px cells and box the cells where differences cluster.

What the boxes found:

1. **Uneven letter spacing** — my 16px bitmap font asset was generated at 32px, so 16px text rendered at 0.5x and 48px at 1.5x. Regenerating at 16px made every size an integer scale.
2. **"Soft" glyph edges** — the browser blends one mid-tone pixel on each side of a stroke. I measured the blend from captures and wrote a small shader for it.
3. **Transitions too fast** — I advanced transition steps by summing frame times, so one long scene-load frame swallowed steps (0.2s transitions finished in 75ms). Switched to real elapsed time.
4. **The customer at the counter "breathed" wrong** — original moves up 2px only; mine did ±2px.

Office screen went from 96.9% to 99.0%, plus 95 automated end-to-end playthrough checks in a real Windows build.

Biggest lesson: "looks similar" isn't verification, and neither is a single match %. You need something that points at *where* it's different.

Full devlog (Korean, lots of images): https://ddkk0714.github.io/devlog/2026/12/01/revive-web-to-unity/
