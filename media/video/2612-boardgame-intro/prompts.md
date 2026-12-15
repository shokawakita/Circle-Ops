# 映像生成プロンプト（Google Flow / Veo 3.1 用）

## 使い方

1. 各ショットの「プロンプト」をコピーし、末尾に **共通スタイル** を付けて Flow に貼る
2. モデルは **Veo 3.1 Lite**（1本10クレジット）。どうしてもリアルさが足りないショットだけ Fast（20クレジット）
3. 画面比率は 16:9。長さは8秒（選べる場合）
4. 1ショット2〜3回生成して一番いいものを選ぶ
5. 気になる点（顔が崩れた、動きが不自然、など）を Claude に伝えると、プロンプトを直します

英語で書いているのは、映像生成AIは英語の指示のほうが意図どおりに動きやすいためです。
各ショットに日本語の要約を付けています。

### 音声について

Veo は映像と一緒に音も作ります。日本語のセリフは崩れやすいので、
**セリフはしゃべらせず、ガヤ・笑い声・物音だけ**にしています。
言葉はテロップとナレーションで入れます（バラエティ番組風）。

---

## 共通スタイル（全ショットの末尾に付ける）

```
Style: realistic handheld documentary footage, shot on a 35mm lens, natural window light mixed with warm indoor lighting, slight film grain, natural skin texture with pores and small imperfections, candid unposed moments, real people not models. Setting: a bright rented community room in Yokohama, Japan, with long wooden tables, plain unbranded board game boxes, cards and wooden pieces, paper cups of tea, bowls of snacks. People: ordinary Japanese adults in their 20s to 40s, casual everyday clothes. Audio: room ambience, natural laughter and indistinct friendly chatter, no clear spoken words, no music. Do not include: on-screen text, subtitles, logos, brand names, recognizable commercial board games, alcohol, smartphones in hands, romantic or couple-like framing.
```

> 「AIっぽさ」を消すポイント：手持ちカメラ、フィルムの粒子、肌の質感、モデルではない普通の人、ポーズを取っていない瞬間。
> ツルツルの肌・完璧な照明・カメラ目線は避ける。

---

## キャラクター設定

同じ人物を何度も登場させるため、見た目の文を毎回そのまま貼ります（言い回しを変えると別人になりやすい）。
Flow で「画像から動画」「素材（参照画像）を使う」機能が使える場合は、先に静止画を作って参照させると顔がそろいます。

| 記号 | 見た目の文（プロンプトに貼る） |
|---|---|
| HOST | `the host, a cheerful Japanese man in his late 20s with short black hair, thin round silver metal-frame glasses and a big smile, wearing a plain white T-shirt under an open gray zip-up hoodie, black shorts, and a black lanyard staff badge` |
| NEWBIE | `a slightly shy Japanese woman in her late 20s with shoulder-length brown hair, wearing a beige knit cardigan over a white shirt` |
| POKER | `a Japanese man in his mid 30s with black-rimmed glasses and a neat side part, wearing a navy button-up shirt` |
| RULE | `a serious Japanese woman in her 30s with a short bob haircut, wearing a gray sweatshirt` |

※ HOST の見た目は確定（20代後半の男性・メガネあり・白Tシャツ＋グレーのパーカー＋黒の半ズボン）。
※ POKER も黒縁メガネなので、HOST は「細い丸型の銀縁メガネ」にして見分けやすくしている。
※ 主催者だと分かるように黒いストラップのスタッフ名札を付けている。不要なら `and a black lanyard staff badge` を消す。

### キャラクター静止画のプロンプト（1日目に作る）

```
Candid portrait photo of [キャラクターの見た目の文], sitting at a long wooden table in a bright community room, natural window light, shot on 35mm, slight film grain, natural skin texture, looking slightly off camera, upper body, realistic, not a model.
```

---

## ショット別プロンプト

### S01 つかみ：タワーが崩れる ★★★
積み木タワーを5人で囲み、1本抜いたらスローで崩れ、全員が叫んで大笑い。

```
Close-medium shot of five Japanese adults leaning around a tall wooden block-stacking tower on a table, holding their breath. One person slowly pulls out a single block with two fingers. The tower wobbles and collapses in slow motion. Everyone throws their hands onto their heads and screams, then bursts into laughter, one person falls back in their chair laughing.
```

### S04 入口の前で3往復 ★★★
NEWBIE がドアの前で迷い、離れて戻ってくる。

```
Medium shot in a quiet building hallway. [NEWBIE] stands in front of a closed door with a small paper sign, takes a deep breath, reaches for the handle, hesitates, pulls her hand back, walks a few steps away down the hallway, stops, turns around and walks back to the door again. Comedic timing, subtle nervous expression.
```

### S05 主催者の全力お出迎え ★★★
ドアが開くと HOST が全力で手を振る。NEWBIE はのけぞってから笑う。

```
The door opens from inside. [HOST] greets the visitor with both arms waving high above his head and an enormous enthusiastic smile, almost bouncing. In the foreground, seen over her shoulder and then in profile, [NEWBIE] leans back in surprise for a moment, then laughs and gives a small wave back. Warm, funny moment.
```

### S06 受付：名札とお菓子 ★★
名札にニックネームを書く手元 → お茶とお菓子のテーブル。

```
Close-up of a hand writing a short nickname in marker on a blank name sticker on a reception table, then the camera pans slowly to a table with paper cups of green tea, a water jug, and bowls of assorted Japanese snacks and chocolates. Soft natural light, cozy and welcoming.
```
※ 名札の文字は崩れる可能性が高い。崩れていたら名札部分をぼかすか、編集でテロップを上に重ねる。

### S07 ルール説明が長い ★★★
RULE が分厚い説明書を真剣に読み、周りがうなずく。

```
Medium shot at a game table. [RULE] holds a thick rulebook with both hands and reads it out very seriously, pointing at the page with one finger. Four other Japanese adults around the table nod politely and continuously. The game board in front of them is plain and unbranded. Slightly comedic, long-explanation atmosphere.
```

### S08 全員わかってない ★★★
うなずいている3人の顔のアップ。目が泳いでいる。

```
Quick sequence of close-ups on three different Japanese adults at a game table, each nodding slowly and politely while their eyes drift, blink, and look completely lost, one subtly glancing at the person next to them for help. Deadpan comedy, natural expressions, no one speaking.
```

### S09 やりながら覚えましょう ★★
HOST が説明書を閉じて、みんながほっとして笑う。

```
[HOST] gently takes the thick rulebook, closes it with a smile, and makes an open-handed "let's just start playing" gesture to the table. The players exhale in relief and laugh, someone claps once. Warm and lighthearted.
```

### S10 手元のプレイ ★
カードやタイルを置き、指さして確認し合う。

```
Overhead close-up of several hands placing cards and small wooden pieces on a plain unbranded game board, one hand hovers uncertainly, another hand points to suggest a different spot, then both hands give a small thumbs up. Natural light, tactile details.
```

### S11 席替えタイム ★★
ベルを鳴らすと全員が移動。1人はお菓子の器を抱えて移動。

```
Wide shot of the community room. [HOST] rings a small handheld bell. Everyone stands up and swaps tables in a cheerful shuffle. One man carefully carries his paper cup of tea and an entire bowl of snacks with both hands as he moves to the new table, and others laugh when they notice.
```

### S12 さっきの人がいちばん笑っている ★★★
新しいテーブルで NEWBIE がカードを見せて大笑い。

```
Medium shot at a different game table. [NEWBIE] reveals a card with a triumphant grin, and the three other players around her groan and then burst out laughing together, she laughs the hardest, covering her mouth. Relaxed, joyful, like old friends.
```

### S13 新作、駒が多い ★
新しいゲームの箱を開けると大量の駒。

```
Close-medium shot of a group opening a brand new plain unbranded board game box. Inside are hundreds of colorful wooden pieces and many card decks. Most players' eyes light up with excitement, while one player freezes and stares at the pile with an overwhelmed expression.
```

### S14 ポーカーフェイスができない ★★★
チップだけの卓。POKER が無表情を作ろうとして失敗する。

```
Close-up of [POKER] at a casual card table with only colorful plastic chips, no money. He peeks at his two playing cards and tries very hard to keep a straight poker face, but his eyebrows twitch, the corners of his mouth keep rising into a grin, and he has to press his lips together. Subtle physical comedy, realistic.
```

### S15 オールインしたらバレバレ ★★
自信満々にチップを全部出す → 全員が即座に降りる → がっくり。

```
Medium shot at the casual card table with only plastic chips. [POKER] confidently pushes all his chips to the center with both hands. Immediately, all the other players fold their cards face down at the same time without hesitation. He looks around, then slumps his shoulders and drops his head onto the table while everyone laughs.
```

### S16 安心な場：引きのショット ★★
部屋全体。3卓で笑っている。

```
Slow wide establishing shot of the whole community room with three game tables, about thirteen Japanese adults playing board games, laughing and talking naturally, tea and snacks on the tables. Calm, safe, friendly atmosphere, afternoon light through the windows.
```

### S17 最後のお菓子は真剣勝負 ★★
2人の手が同時に最後のお菓子へ → 真顔でじゃんけん → 卓が盛り上がる。

```
Close-up of a snack bowl with a single chocolate left. Two hands reach for it at the exact same moment and freeze. Cut to the two players, both Japanese women, looking at each other with exaggerated seriousness, then they play rock paper scissors dramatically while the rest of the table leans in and cheers.
```

### S18 勝った本人より喜ぶ主催者 ★★
誰かが勝つと、HOST のほうが大喜び。

```
A player at the game table quietly wins and smiles modestly. Next to them, [HOST] jumps up with a huge fist pump and celebrates far more than the winner, and the whole table laughs at him. Energetic and funny.
```

### S19 ご飯会へ ★
夜の街を5〜6人が歩く後ろ姿。

```
Evening street in Yokohama after dark, shot from behind: a group of five or six Japanese adults in casual coats walking together down the sidewalk, chatting and laughing, warm street lights and blurred shop lights in the background with no readable signs. Natural, candid.
```

### S21 おまけ：また崩れる ★
全員で慎重に積み直す → また崩れる。

```
Five Japanese adults are carefully rebuilding a wooden block-stacking tower together with intense concentration. The very moment the last block is placed, the whole tower collapses again. Everyone freezes in silence for a second, then bursts out laughing.
```

---

## うまくいかないときの直し方

| 症状 | 直し方 |
|---|---|
| 肌がツルツルでCGっぽい | `natural skin texture, slight film grain, documentary` を前に移す。Fast モデルを試す |
| 全員がカメラ目線 | `nobody looks at the camera` を追加 |
| 手や指が崩れる | 手元のアップを減らす。手の動きを1つに絞る |
| 動きが多すぎて破綻 | 1ショットの動作を2つまでに減らす |
| 実在のゲームっぽいものが出る | `plain unbranded`, `no logos` を強める。ゲーム名を書かない |
| 日本語っぽいセリフが崩れて聞こえる | 編集で音量を下げ、BGMと効果音に置き換える |
| 顔がショットごとに違う | 参照画像（静止画）から生成する。無理ならその人物のアップを減らす |
