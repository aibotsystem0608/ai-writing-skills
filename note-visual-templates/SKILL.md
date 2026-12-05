---
name: note-visual-templates
description: noteの記事（らぼAI実践ノート）のサムネイルと、本文の図・表・まとめ画像を、決まった見た目で作るためのテンプレート。サムネ、アイキャッチ、見出し画像、図解、比較表、チェックリスト、目次、結論のまとめ画像を作る・頼む・描くときは、テンプレートという言葉がなくても必ずこのスキルを使う。
---

# らぼAI実践ノートの見た目テンプレート

これは写しです。正本は別の場所にあり、このファイルは正本から自動で作っています。

## 使い方
0. このチャットで初めて図・表・サムネを頼まれたら、作る前に「新しいチャットに下書きだけ渡すと、きれいに作れます」と1回だけ伝える。
1. 何を作るかで、下の「サムネ」か「図・表（ジンのテンプレート）」のどちらかを選ぶ。図に挿絵を入れるときは「挿絵の描き方」も読む。
2. 選んだテンプレートの画像を見て、色・地・帯・罫線・余白をまねる。中の文字だけを記事に合わせて入れる。
3. 数字や文字は、記事の本文と1字ずつ合わせる。本文にない数字を足さない。
4. 画像を開けないときは、下の「画像の場所」のURLから読む。それもできなければ、この文章の説明だけで作る。

## サムネ


### 固定する枠
- 地：クリーム色
- 見出し：大きな紺文字（問い、または結果の一言）。文字が基本の主役
- フック：1つだけ大きく（数字か、結果の一言。赤で）
- ブランド名「らぼAI実践ノート」：小さく
- キャンバス：1280×670

### 変えてよい所
- ロボット：誰の記事かの印として毎回入れる。位置と表情は記事に合わせて変えてよい

- 見本：assets/thumbnail/thumbnail-sample.png（この形が基準）
- ロボットの絵：assets/robot/ （表情12種・驚き顔・紹介ポーズ・切り抜き・アイコン・表情の一覧）。記事に合う表情を1つ選ぶ

## 図・表（ジンのテンプレート）

共通：クリーム色の紙、左にリングのとじ穴、薄い罫線。手帳のページのような見た目にそろえる。

- assets/jin/toc.png：目次。紺の見出し帯＋チェック欄つきの行。記事の頭の目次に
- assets/jin/body.png：本文。赤の見出し帯＋罫線。節の要点を数行で見せるときに
- assets/jin/lined-note.png：見出しなしの罫線だけ。短い一言・引用・まとめに
- assets/jin/diagram.png：上に画像の枠、下に説明の行。スクショや図に説明を添えるときに
- assets/jin/2col-compare.png：紺とオレンジの2列。AとBを比べるとき（前と後、できた／できなかった）
- assets/jin/checklist.png：緑の見出し帯＋チェック欄。手順・持ち物・確かめる項目に
- assets/jin/review-watercolor.png：水彩の枠＋チェック欄＋星。評価やおすすめのまとめに
- assets/jin/3col.jpg：紺・緑・オレンジの3列。3つを並べて比べるときに
- assets/jin/3step.jpg：3つの箱と矢印。手順や流れを3段で見せるときに
- assets/jin/table.jpg：赤い見出し＋3列5行の表。項目ごとに並べる表に
- assets/jin/caution.jpg：オレンジの注意の枠。気をつけること・落とし穴に
- assets/jin/conclusion-handwritten.png：記入例。黄色の【先に結論】＋手書き風の文字、赤の強調と下線、青の下線
- assets/jin/conclusion-handwritten-doodle.png：上の記入例に、右下のキャラの落書きを足したもの

## 挿絵の描き方

（どの描き方でも共通）挿絵は、図形やSVGコードで描かない。画像生成で描いてから、ジンのテンプレートの中に置く。文字とレイアウトはテンプレート通りに組む。挿絵の中に文字は入れない。

### 水彩（色えんぴつ＋淡い水彩）
25本目の図で、とても良かった描き方。
- 線：茶色〜濃いグレーの細い色えんぴつ・鉛筆（真っ黒の太い線にしない）
- 塗り：淡い水彩のにじみと、うっすらした色えんぴつの陰影（ベタ塗りにしない）
- 背景：紙のクリーム色（#FAF6E8 系）になじませるか透過にして、四角い境目を見せない
- 描くもの：たとえの物（お弁当・USBケーブルなど）を1つ、やわらかく
- 人を描くとき：ゆるい絵本・雑誌の挿絵風。目や口は線や点。リアルな顔・アニメ絵にしない
- 見本：assets/illustration/watercolor-sample-bento.jpg、watercolor-sample-before-after.jpg、watercolor-sample-mcp-connector.jpg
- 画像生成の指定（英語）：hand-drawn watercolor and colored pencil editorial illustration, delicate warm brown-gray pencil outlines, soft pastel watercolor wash, cozy Japanese zine notebook sketch style, isolated on flat warm cream paper background #FAF6E8, no text, no letters
  （人を入れるときは末尾に , simple cute minimalist face, not anime, not realistic を足す）

## 画像の場所（URL）

- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/thumbnail/thumbnail-sample.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-cutout.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-01.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-02.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-03.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-04.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-05.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-06.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-07.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-08.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-09.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-10.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-11.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-12.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expr-surprised-whiteeyes.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expressions-dark.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-expressions2.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-icon-nobg.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-icon.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-pose-introduce-left.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/robot/labo-robot-pose-introduce.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/2col-compare.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/3step.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/3col.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/checklist.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/review-watercolor.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/diagram.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/body.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/lined-note.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/caution.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/toc.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/table.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/conclusion-handwritten.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/conclusion-handwritten-doodle.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/watercolor-sample-before-after.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/watercolor-sample-bento.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/watercolor-sample-mcp-connector.jpg
