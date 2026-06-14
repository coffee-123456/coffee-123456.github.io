# AGENTS.md

## Build & Run

- Open `index.html` in a web browser to play the game
- No build step required - pure HTML/CSS/JavaScript

## Test

- Manual testing in browser
- Test all 3 games and 6 levels each
- Verify back buttons work from all screens
- Test level unlock progression

## Architecture

- Multiple HTML files - one main menu + three games + reflection
- Pure frontend - no server required
- Child-friendly learning game for ages 6-8

## Files

- `index.html` - Main menu with game selection
- `beach-game.html` - 淨灘行動 (環保教育遊戲)
- `arts-game.html` - 藝術人文 (音樂、藝術家、節日、文化)
- `card-game.html` - 紙牌配對 (記憶力遊戲)
- `reflection.html` - 課後心得 (AI學習反思)

## Games Content

### 淨灘行動 (beach-game.html)
1. Level 1: 8件垃圾、30秒
2. Level 2: 12件垃圾、35秒
3. Level 3: 15件垃圾、40秒
4. Level 4: 18件垃圾、40秒
5. Level 5: 22件垃圾、45秒
6. Level 6: 25件垃圾、50秒

### 藝術人文 (arts-game.html)
1. Level 1: 認識樂器
2. Level 2: 藝術家
3. Level 3: 傳統節日
4. Level 4: 傳統工藝
5. Level 5: 傳統戲曲
6. Level 6: 文化保存

### 紙牌配對 (card-game.html)
1. Level 1: 6對配對
2. Level 2: 8對配對
3. Level 3: 10對配對
4. Level 4: 12對配對
5. Level 5: 15對配對
6. Level 6: 18對配對

### 課後心得 (reflection.html)
- AI學習反思與總結
- 內容：AI在教育、醫療、商業及日常生活的應用
- 重點：便利性、挑戰性、資訊倫理、避免過度依賴

## Navigation

- Main menu → 選擇遊戲 → 選擇關卡 → 遊戲畫面
- 每個畫面都有返回按鈕
- 初始解鎖3個關卡，達成條件解鎖下一關

## Game Features

- 分數系統
- 進度條/計時器
- 1-3顆星評分系統
- 適合6-8歲的色彩設計
- 環保教育知識
