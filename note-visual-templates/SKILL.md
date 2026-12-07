---
name: note-visual-templates
description: noteの記事（らぼAI実践ノート）のサムネイルと、本文の図・表・まとめ画像を、決まった見た目で作るためのテンプレート。サムネ、アイキャッチ、見出し画像、図解、比較表、チェックリスト、目次を作る・頼む・描くときは、テンプレートという言葉がなくても必ずこのスキルを使う。記事の冒頭の「先に結論」の図は、note-conclusion-figure を使う。
---

# らぼAI実践ノートの見た目テンプレート

これは写しです。正本は別の場所にあり、このファイルは正本から自動で作っています。

## 使い方
0. このチャットで初めて図・表・サムネを頼まれたら、作る前に「新しいチャットに下書きだけ渡すと、きれいに作れます」と1回だけ伝える。
0-2. 記事の冒頭の「先に結論」の図は、note-conclusion-figure スキルで作る（そのスキルがないときだけ、下の「結論」を見る）。
1. 何を作るかを選ぶ：サムネ／結論／表／図／そのほか／写真。結論・表・図・そのほかは「図・表（ジンのテンプレート）」の、その見出しの下だけを見る。写真とスクショは「写真の加工」を見る（ノートの紙に載せない）。
1-2. 絵を入れるときは、どう描くかを「挿絵の描き方」から1つ選ぶ：水彩／絵本ふう／落書き。言われなければ水彩。表には絵を入れない。絵本ふうはノートの紙を使わず、1枚の絵にする。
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

共通：クリーム色の紙、左にリングのとじ穴、薄い罫線。手帳のページのような見た目にそろえる。1つの記事の中で、白い背景など別の見た目を混ぜない（絵本ふうの1枚絵と、写真・スクショは別）。

### 結論
- assets/jin/lined-note.png：見出しなしの罫線だけ。結論・短い一言・引用に
- assets/jin/conclusion-handwritten.png：見本。黄色の【先に結論】＋手書き風の文字、赤の強調と下線、青の下線
- assets/jin/sample-conclusion-27.png：見本。結論を番号で2つ＋お願い1行、右下に内容に合った小さな絵

### 表
- assets/jin/table.jpg：赤い見出し＋3列5行の表。項目ごとに並べる表に
- assets/jin/sample-table-plan-27.png：見本。一番見せたい列だけ赤い見出し＋うすい色
- assets/jin/sample-table-gpu-27.jpg：見本。できた・できなかったを色つきの印で見せる
- assets/jin/sample-table-howmany-27.png：見本。答えの行だけ黄色＋赤い大きめの数字

### 図
- assets/jin/diagram.png：上に画像の枠、下に説明の行。絵や図に説明を添えるときに（写真・スクショには使わない）
- assets/jin/3step.jpg：3つの箱と矢印。手順や流れを3段で見せるときに
- assets/jin/2col-compare.png：紺とオレンジの2列。AとBを比べるとき（前と後、できた／できなかった）
- assets/jin/3col.jpg：紺・緑・オレンジの3列。3つを並べて比べるときに
- assets/jin/sample-compare-kitchen-27.jpg：見本。たとえを水彩の絵2枚で比べる
- assets/jin/sample-two-ways-27.png：見本。2つの方法を左右に並べ、片方は本物の画面

### そのほか
- assets/jin/body.png：本文。赤の見出し帯＋罫線。節の要点を数行で見せるときに
- assets/jin/caution.jpg：オレンジの注意の枠。気をつけること・落とし穴に
- assets/jin/checklist.png：緑の見出し帯＋チェック欄。手順・持ち物・確かめる項目に
- assets/jin/toc.png：目次。紺の見出し帯＋チェック欄つきの行。記事の頭の目次に
- assets/jin/review-watercolor.png：水彩の枠＋チェック欄＋星。評価やおすすめのまとめに
- assets/jin/conclusion-handwritten-doodle.png：前の見本。キャラの落書き入り（いまは結論の図にキャラを入れない）

## 挿絵の描き方

（どの描き方でも共通）挿絵は、図形やSVGコードで描かない。画像生成で描いてから、ジンのテンプレートの中に置く。文字とレイアウトはテンプレート通りに組む。挿絵の中に文字は入れない。

描き方は3つ。図の内容で1つ選ぶ（1枚の図の中で混ぜない）。言われなければ水彩にする。表には挿絵を入れない。
- 水彩：たとえ、物の紹介、しくみ
- 絵本ふう：困った場面、気持ち（キャラを入れてよいのはここだけ）
- 落書き：結論、比べ、まとめ（内容に合ったものを描く）

### 水彩（色えんぴつ＋淡い水彩）
- 使う所：たとえ、物の紹介、しくみの図。描き方を言われなければ、これにする
- キャラ（きなこ・ロボットなど）は入れない
25本目の図で、とても良かった描き方。
- 線：茶色〜濃いグレーの細い色えんぴつ・鉛筆（真っ黒の太い線にしない）
- 塗り：淡い水彩のにじみと、うっすらした色えんぴつの陰影（ベタ塗りにしない）
- 背景：紙のクリーム色（#FAF6E8 系）になじませるか透過にして、四角い境目を見せない
- 描くもの：たとえの物（お弁当・USBケーブルなど）を1つ、やわらかく
- 人を描くとき：ゆるい絵本・雑誌の挿絵風。目や口は線や点。リアルな顔・アニメ絵にしない
- 見本：assets/illustration/watercolor-sample-bento.jpg、watercolor-sample-before-after.jpg、watercolor-sample-mcp-connector.jpg
- 画像生成の指定（英語）：hand-drawn watercolor and colored pencil editorial illustration, delicate warm brown-gray pencil outlines, soft pastel watercolor wash, cozy Japanese zine notebook sketch style, isolated on flat warm cream paper background #FAF6E8, no text, no letters
  （人を入れるときは末尾に , simple cute minimalist face, not anime, not realistic を足す）

### 絵本ふう（太い線＋水彩、絵が画面いっぱい）
18本目の「増えすぎると起きる3つのこと」の描き方。
- 使う所：困った場面、気持ち、「こうなると大変」を一目で見せたい所
- 線：太めの紺のペン線。少しゆれた手描きの線
- 塗り：水彩のにじみ。紺・オレンジ・クリーム色が中心
- 背景：クリーム色の紙。ノートの紙（リングや罫線）は使わず、1枚の絵として作る
- 文字：絵の中には描かせない。題名は上に、説明は吹き出しの中に、あとから入れる（吹き出しは3つまで）
- キャラ：入れてよいのは、この描き方のときだけ
- キャラの決め方：描く前に「誰が・何をして・どんな顔か」を1文で決める。伝えたいことを読んで、読者が「あるある」と思う場面を1つ選ぶ。例：メモリが増えすぎて困る →「きなこが、書類の山にうもれて、目を回している」
- キャラがいなくても伝わる図なら、入れずに水彩か落書きにする
- 見本：assets/illustration/picturebook-sample-too-much.png、picturebook-sample-room.png
- 画像生成の指定（英語）：hand-drawn picture book illustration, thick wobbly navy ink outlines, loose watercolor wash, navy orange and cream palette, full-scene composition with empty speech bubbles, warm cream paper background #FAF6E8, no text, no letters

### 落書き（手書きの枠と、線だけの小さな絵）
24本目の結論の図の描き方。
- 使う所：結論、2つの比べ、まとめ
- 線：紺かオレンジの細いペン線。塗らないか、うすく1色だけ
- 枠：定規で引かない、少しゆれた手書きの枠
- 大きさ：小さく。文字のじゃまをしない右下やすみに置く
- 描くもの：その図の内容に合ったものを描く。結論の図なら、先に結論を1文で読み、それを表す物か場面を1つ選ぶ。例：「プラグインは、いろいろ詰まったお弁当」→ お弁当箱
- 内容と関係のない飾り（星・キラキラなど）は描かない
- キャラ（きなこ・ロボットなど）は入れない
- 見本：assets/illustration/doodle-sample-conclusion.png、doodle-sample-two-images.png
- 画像生成の指定（英語）：simple hand-drawn doodle icon, thin navy pen line, slightly wobbly, minimal or no fill, zine notebook style, isolated on flat warm cream paper background #FAF6E8, no text, no letters

## 写真の加工

写真とスクショは、ジンのテンプレート（ノートの紙）に載せない。元の写真がそのまま見えるように加工する。
- 渡された写真を、1枚ずつそのまま出さない。先に全部を見て、並べると分かるもの（前と後、手順の続き、比べる物）は、2〜3枚を1枚に組み合わせる
- 組み合わせるときは、高さか幅をそろえ、順番があるものは①②③か矢印を付ける。スマホで文字が読めなくなるなら、縦に並べるか、組み合わせない
- 見せたい所だけに切り抜き、小さい文字は大きくする
- 見てほしい所に赤い枠を付ける
- ひとことは、赤い枠の吹き出しか、上の小さな札で入れる（1枚に2〜3個まで）
- 写真そのものは描き変えない。色や形も変えない
- 名前・メールアドレス・宛先・コードは、ぼかさず塗りつぶす
- 見本：assets/photo/photo-sample-screen-27.jpg（スクショに赤枠と吹き出し）、photo-sample-label-27.jpg（写真に札と吹き出し）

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
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/lined-note.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/conclusion-handwritten.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/sample-conclusion-27.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/table.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/sample-table-gpu-27.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/sample-table-howmany-27.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/sample-table-plan-27.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/2col-compare.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/3step.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/3col.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/diagram.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/sample-two-ways-27.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/sample-compare-kitchen-27.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/checklist.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/review-watercolor.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/body.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/caution.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/toc.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/jin/conclusion-handwritten-doodle.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/watercolor-sample-before-after.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/watercolor-sample-bento.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/watercolor-sample-mcp-connector.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/picturebook-sample-room.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/picturebook-sample-too-much.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/doodle-sample-conclusion.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/illustration/doodle-sample-two-images.png
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/photo/photo-sample-label-27.jpg
- https://raw.githubusercontent.com/aibotsystem0608/ai-writing-skills/main/note-visual-templates/assets/photo/photo-sample-screen-27.jpg
