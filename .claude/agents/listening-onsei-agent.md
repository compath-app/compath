---
name: listening-onsei-agent
description: 愛知県公立高校入試形式の英語リスニング問題の音声（1セット1ファイルのmp3）を、音読さんを使って作るエージェント。
---


# リスニング音声の作成（愛知県公立高校入試・令和8年度形式）

凌央が自作したリスニング問題（第１問〜第３問で1セット）の音声を、音読さん（ondoku3.com、有料プラン）で作り、1セット1ファイルのmp3にまとめる。2026-10-20に「第1回入試実践トライアル」で凌央と1つずつ決めた仕様で、下のプログラムで第1回を作り直して同じものができることを確認済み。

## 準備（初めて使う人・別の人のClaudeで使うとき）
1. Chromeに「Claude in Chrome」を入れて、つないでおく
2. そのChromeで、**本人が**音読さんの有料アカウントにログインしておく（Claudeはログインしない）。音読さんの決まりで、音声教材として使う間は有料プランの契約が必要（無料プランはクレジット表記が必須で、音声教材には使えない）
3. claude.ai の「設定」→「機能」で、許可するドメインに `storage.googleapis.com` を追加しておく（音読さんの音声の保存先。これがないと作業場所に音声を取ってこられない）
4. 台本（Word）を渡す

## 決まっていること
- 完成形：**1セット1ファイル（mp3）**。2回読み・無音・最後の「これで、聞き取り検査を終わります。」まで全部入り
- 流れと無音の秒数：令和8年度の本番音源を測った数字（プログラムの build にすべて入っている）。チャイムなし。最初の「受検番号を書く1分」と最後の「見直し1分→やめ」は入れない
- 声（音読さん）
  - 日本語の案内：ななみ(案内)（ja-JP-NanamiNeural_cs）、速さ×1.0。**女性のみ**（本番も日本語は女性だけ）
  - 第１問・第２問の男性：Guy（en-US-GuyNeural）速さ×0.7・高低0（本番より約2%遅い）
  - 第１問・第２問の女性：Aria（en-US-AriaNeural）速さ×0.7・**高低2**（本番より約2%遅い。本番の女性は声が高めなので高低2）
  - 第３問：Aria 速さ×0.6・高低2（本番より約3%速い。本文と疑問文は同じ人）。「問い１」「問い２」は日本語のななみ
  - 英語の話者は男性1人・女性1人だけ（別のナレーターは使わない）。英語はすべてアメリカ英語の声
  - 声選びの経緯：女性はJennyから、本番に近い高めの声としてAria（高低2）に変更。男性はChristopher（「Do you know a good one?」の語尾が上がらない）・Steffan（別のところが不自然）も試したが、Guyのまま
  - 声や速さを変えるときは、本番の台本と同じ英文を読ませて「話している部分の長さ」を測り、本番との差が±5%以内になる速さ設定を選ぶ（本番：男性セリフ14.80秒、女性セリフ9.84秒、第３問の本文＋疑問文24.48秒。英文は令和8年度の台本のJosh・Megのセリフと第３問）
- 声の割り当て（本番どおり）：第１問・第２問では、**本文の最後のセリフを言った人**が疑問文と記号a〜dを読む。「Question」という語と第２問の選択肢の英文は**もう1人**が読む
- 文の整え方（音読さんに入れる前。Wordファイル自体は変えない）
  - 文頭のあいづち・感動詞のあとのコンマを消す（Oh, no → Oh no）
  - 名前が**文の最後**に来るときだけ、名前の前のコンマを消す（…, Nick. → … Nick.）。文の途中の名前のコンマは残す（I want to, Sophie, but … はそのまま。消すと「I want to」が聞き取りにくくなった）
  - ただし、消すと聞きにくくなる文もある（例：「I saw “Snow Mountain” last week, Nick.」は Mountain と Nick がつながって聞きにくくなった）。凌央に指摘されたセリフは、spec.json の "keep_commas" に台本のとおり書くと、その文だけコンマを消さない
  - 文の区切りのコンマは残す
  - 音読さんには**1文ずつ**読ませ、文と文の間は自分の側で入れる：3語以下の短い文（Oh no. / Good. / I see. など）のあとは0.3秒、それ以外は0.6秒
- 日本語の案内は**段落ごと**に読ませる（「第１問。」を単独で読ませると不自然。文の流れの中で読ませると自然）
- 第２問の案内：「丸で囲みなさい」は読み方が直らなかったので「**丸印で囲みなさい**」（問題用紙も「丸印」にそろえるよう凌央に伝える）。「ご」の前後に0.3秒の間を入れる。高さを変える加工はしない
- 音量は文ごとにそろえる。速さや高さを機械で変える加工はしない（キンキンした音になったため）。速さと高さは音読さんの「速度」「高低」の設定だけで決める（jobs.json の speed・pitch は10倍の数字。速さ7＝×0.7、高低20＝2）
- 作業が終わったら、音読さんの速度・高低の設定を×1.0・0に戻しておく

## 手順（1セット約15分）
各作業の前に、「どういう作業をするか」と「予想の所要時間」を凌央に伝える。
1. 台本のWord（「台本・解答」またはまとめの「リスニング◯.docx」）から、読み上げる英文だけを抜き出して spec.json を作る（形はプログラムの先頭の説明どおり）。答え・見出し・日本語訳は入れない。話者の男女は名前と本文から決める（分からなければ凌央に聞く）
2. 下のプログラムを作業場所に `listening_tool.py` として保存し、`python3 listening_tool.py prep spec.json work/` を実行 → work/jobs.json に音読さんへの4つの依頼（M・F・N・JP）ができる
3. 抜き出した英文と男女の割り当てを凌央に見せて確認を取る
4. 凌央のChromeで**新しいタブ**を開いて音読さん（https://ondoku3.com/ja/）へ（凌央が使っているタブはさわらない）。下の「ブラウザで使う関数」を入れてから、jobs.json の4つを1つずつ `await window._start(lang, voice, speed, pitch, text)` → `await window._poll()` で読み上げる（1回の実行は45秒で切れるので、開始と待ちを分ける。WAITが返ったらもう一度 _poll）。返ってきたURLを `curl` で work/M.mp3・F.mp3・N.mp3・JP.mp3 に保存
5. `python3 listening_tool.py build spec.json work/ "◯◯_リスニング.mp3"` を実行。分割の数が合わないとエラーで止まる（音読さんが読み飛ばした等）。最後に「1.5秒より長い無音」の最小・最大が出るので、2.9秒前後〜10.3秒前後に収まっているか確認
6. ファイル名が文字化けしていないか確認してから、凌央に送る。気になる部分は「◯分◯秒あたり」で教えてもらい、その部分の文だけ作り直す。作業が終わったら、自分で開いたタブは閉じる

## 守ること
- 音読さんへのログインは本人がする。Claudeはログインやパスワード入力をしない
- 音読さんの規約：過度な負荷・仕組みの解析は禁止。普通の画面操作で、1依頼ずつ進める
- 音読さんはSSMLの `<speak>` と `<break>` だけ使える。`<prosody>` や `<phoneme>` はエラーや無視になる（試して確認済み）
- うまくいかない処理が出たら、勝手にやり方を変えず、代わりの方法のメリット・デメリット（デメリットがどこまでのものかも）を伝えてから進める
- 返答は日本語で、初心者にも分かる言葉で書く。ファンクションキー（F1〜F12）を使う手順は書かない
- 男女を耳で聞き分けることはできない。割り当ては音読さんで指定した声で判断し、耳での確認は凌央に頼む

## ブラウザで使う関数（音読さんのページで javascript_tool に入れる）
```javascript
window._alerts=[]; window.alert=(m)=>{window._alerts.push(String(m))};   // ポップアップで止まらないようにする
window._start=async function(lang,voice,speed,pitch,text){const L=document.querySelector('#id_language'); if(L.value!==lang){L.value=lang; L.dispatchEvent(new Event('change',{bubbles:true})); await new Promise(r=>setTimeout(r,2500));}
 const sel=document.querySelector('#id_voice'); sel.value=voice; sel.dispatchEvent(new Event('change',{bubbles:true})); if(sel.value!==voice) return 'VOICE NOT FOUND';
 const sp=document.querySelector('#id_speed'); sp.value=speed; sp.dispatchEvent(new Event('input',{bubbles:true})); sp.dispatchEvent(new Event('change',{bubbles:true}));
 const pi=document.querySelector('#id_pitch'); pi.value=pitch; pi.dispatchEvent(new Event('input',{bubbles:true})); pi.dispatchEvent(new Event('change',{bubbles:true}));
 const ta=document.querySelector('#id_text'); ta.value=text; ta.dispatchEvent(new Event('input',{bubbles:true}));
 window._n0=window._alerts.length; const au=document.querySelector('audio'); window._prev=au?(au.currentSrc||au.src):''; document.querySelector('#submit').click(); return 'started';};
window._poll=async function(){for(let i=0;i<70;i++){ if(window._alerts.length>window._n0) return 'ALERT:'+window._alerts.slice(window._n0).join('|'); const a=document.querySelector('audio'); const s=a?(a.currentSrc||a.src):''; if(s&&s!==window._prev){a.pause();a.currentTime=0;return s;} await new Promise(x=>setTimeout(x,500)); } return 'WAIT';};
```

## プログラム（listening_tool.py）
使う道具：python3、numpy、soundfile、ffmpeg（なければ pip install --break-system-packages numpy soundfile）
```python
# -*- coding: utf-8 -*-
"""愛知県公立高校入試（令和8年度）形式のリスニング音声を1セット1ファイルで組み立てる。

使い方:
  python3 listening_tool.py prep  spec.json  work/      # 音読さんに入れる文のリスト(work/jobs.json)を作る
  （音読さんで jobs.json の4つの依頼を読み上げ、音声を work/M.mp3 F.mp3 N.mp3 JP.mp3 として保存）
  python3 listening_tool.py build spec.json  work/  出力.mp3   # 組み立て＋無音の秒数チェック

spec.json の形:
{
 "q1": {"dialog": [["M","..."],["F","..."],["M","..."],["F","..."]], "question": "Which shows caps?"},
 "q2": [ {"dialog": [["F","..."],["M","..."],["F","..."]], "question": "What is true about this story?",
          "choices": ["a の英文","b","c","d"]},
         {"dialog": [...], "question": "What will the woman say next?", "choices": [...]} ],
 "q3": {"text": "第3問の本文", "questions": ["問1の疑問文","問2の疑問文"]},
 "keep_commas": ["名前の前のコンマを消すと聞きにくくなったセリフ（台本のとおりに書く）"]   ← なくてもよい
}
M=男性、F=女性。英文はWordのまま（’ や “ ” が入っていてよい）。
"""
import json, os, re, subprocess, sys
import numpy as np
import soundfile as sf

SR = 24000

# ---- 音読さんの設定（2026-10-20 凌央と決定）----
VOICES = {  # (言語, 声, 速さ×10, 高低×10)
    'M':  ('en-US', 'en-US-GuyNeural', 7, 0),  # 第1・2問の男性（×0.7＝本番より約2%遅い。Christopher・Steffanも試したが、Guyに決定）
    'F':  ('en-US', 'en-US-AriaNeural',  7, 20),   # 第1・2問の女性（×0.7・高低2＝本番より約2%遅い。本番の女性は声が高めなので高低2）
    'N':  ('en-US', 'en-US-AriaNeural',  6, 20),   # 第3問（本文も疑問文も同じ女性、×0.6・高低2＝本番より約3%速い）
    'JP': ('ja-JP', 'ja-JP-NanamiNeural_cs', 10, 0),  # 日本語の案内：ななみ(案内)、×1.0
}
SEP_EN = '<break time="2500ms"/>'
SEP_JP = '<break time="3000ms"/>'

# ---- 日本語の案内（段落ごとに読ませる。「第１問。」などを文の流れの中で読ませるため）----
JP_BLOCKS = [
    'それでは、聞き取り検査の説明をします。問題は第１問から第３問までの三つに分かれています。必要があれば、メモをとってもよろしい。',
    '第１問。第１問は、対話と、対話についての問いを聞きます。そのあと、もう一度、繰り返します。問いに対する答えとして正しいものを、次のグラフのＡからＤまでの中から一つ選びなさい。正しいものは、一つしかありません。それでは、聞きます。',
    '第２問。第２問は、１番と２番の二つあります。それぞれについて、対話と、対話についての問い、問いに対する答えを聞きます。そのあと、もう一度、繰り返します。問いに対する答えとして正しいものは解答欄の「せい」の文字を、誤っているものは解答欄の<break time="200ms"/>「ご」<break time="200ms"/>の文字を、それぞれ丸印で囲みなさい。正しいものは、各問いについて一つしかありません。それでは、聞きます。',
    '第３問。第３問は、英語による説明と、説明についての問いを聞きます。そのあと、もう一度、繰り返します。問いは二つあります。問いに対する答えとして正しいものを、次のａからｄまでの中から一つ選びなさい。正しいものは、各問いについて一つしかありません。解答時間はそれぞれ１０秒です。それでは、聞きます。',
    'それでは、もう一度聞きます。', '１番。', '２番。', '問い１。', '問い２。',
    'これで、聞き取り検査を終わります。',
]

# ---- 文の整え方（凌央のルール）----
NAMES_EXTRA = ['Sophie', 'Daniel', 'Nick', 'Emily', 'Ben', 'Kate', 'Josh', 'Meg']
INTERJ = ['Oh', 'Well', 'Yes', 'No', 'OK', 'Wow', 'Hi', 'Hello', 'Hey']
ABBR = ['U.S.', 'U.K.', 'Mr.', 'Ms.', 'Mrs.', 'Dr.', 'a.m.', 'p.m.']

def names_in(spec):
    """台本に出てくる人名（大文字で始まる語のうち、文頭以外にも出てくるもの）＋よくある名前"""
    words = set()
    texts = [t for _, t in spec['q1']['dialog']] + [t for b in spec['q2'] for _, t in b['dialog']]
    for t in texts:
        for m in re.finditer(r'(?<![.?!]\s)(?<!^)\b([A-Z][a-z]+)\b', t):
            words.add(m.group(1))
    return sorted(set(NAMES_EXTRA) | {w for w in words if w not in ('I', 'The', 'A', 'Then', 'But', 'And')})

KEEP = set()   # spec の "keep_commas" に入れた文は、名前の前のコンマを消さない

def tts_text(t, names):
    keep = t in KEEP
    t = t.replace('’', "'").replace('‘', "'").replace('“', '').replace('”', '')
    for n in ([] if keep else names):   # 名前が文の最後に来るときだけ、名前の前のコンマを消す（…last week Nick.）
        t = re.sub(r',\s+' + re.escape(n) + r'(?=[.?!])', ' ' + n, t)
    for w in INTERJ:  # 文頭のあいづち・感動詞のあとのコンマを消す（Oh, no → Oh no）
        t = re.sub(r'(^|(?<=[.?!]\s))' + w + r',\s', lambda m: m.group(1) + w + ' ', t)
    return t

def sents(t):
    for i, a in enumerate(ABBR): t = t.replace(a, f'@@{i}@@')
    out = [x for x in re.split(r'(?<=[.?!])\s+', t.strip()) if x]
    for i, a in enumerate(ABBR): out = [x.replace(f'@@{i}@@', a) for x in out]
    return out

def other(v): return 'F' if v == 'M' else 'M'

# ---- 声の割り当て（令和8年度の本番音源に合わせたルール）----
# 第1・2問：本文の最後のセリフを言った人(last)が疑問文と記号a〜dを読む。
#           「Question」という語と第2問の選択肢の英文は、もう1人(other)が読む。
# 第3問：本文と疑問文は同じ女性(N)。「問い１」「問い２」は日本語のななみ。
def plan(spec):
    KEEP.clear(); KEEP.update(spec.get('keep_commas', []))
    names = names_in(spec)
    need = {'M': [], 'F': [], 'N': []}
    def add(v, t):
        for s in sents(tts_text(t, names)):
            if s not in need[v]: need[v].append(s)
    q1 = spec['q1']; last = q1['dialog'][-1][0]
    for v, t in q1['dialog']: add(v, t)
    add(other(last), 'Question.'); add(last, q1['question'])
    for b in spec['q2']:
        last = b['dialog'][-1][0]
        for v, t in b['dialog']: add(v, t)
        add(other(last), 'Question.'); add(last, b['question'])
        for l in 'ABCD': add(last, l + '.')
        for c in b['choices']: add(other(last), c)
    add('N', spec['q3']['text'])
    for q in spec['q3']['questions']: add('N', q)
    return names, need

def cmd_prep(spec_path, work):
    spec = json.load(open(spec_path, encoding='utf-8')); os.makedirs(work, exist_ok=True)
    names, need = plan(spec)
    jobs = []
    for v in ['M', 'F', 'N']:
        lang, voice, speed, pitch = VOICES[v]
        jobs.append({'file': v + '.mp3', 'lang': lang, 'voice': voice, 'speed': speed, 'pitch': pitch, 'count': len(need[v]),
                     'items': need[v], 'text': '<speak>' + SEP_EN.join(need[v]) + '</speak>'})
    lang, voice, speed, pitch = VOICES['JP']
    jobs.append({'file': 'JP.mp3', 'lang': lang, 'voice': voice, 'speed': speed, 'pitch': pitch, 'count': len(JP_BLOCKS),
                 'items': JP_BLOCKS, 'text': '<speak>' + SEP_JP.join(JP_BLOCKS) + '</speak>'})
    json.dump(jobs, open(os.path.join(work, 'jobs.json'), 'w', encoding='utf-8'), ensure_ascii=False, indent=1)
    for j in jobs: print(j['file'], j['voice'], '速さ', j['speed'] / 10, '高低', j['pitch'] / 10, '文の数', j['count'], '文字数', len(j['text']))

# ---- 音声の処理 ----
def load(path):
    w = path + '.24k.wav'
    subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', path, '-ac', '1', '-ar', str(SR), w], check=True)
    a, _ = sf.read(w, dtype='float32'); return a

def frames(a, step):
    W = int(SR * step); r = np.array([np.sqrt(np.mean(a[i:i + W] ** 2)) for i in range(0, len(a) - W, W)])
    return r, W

def segments(a, min_sil, step=0.01):
    r, W = frames(a, step); th = r.max() * 0.02; out = []; on = False; st = last = 0
    for k, v in enumerate(r):
        if v > th:
            if not on: on = True; st = k
            last = k
        elif on and (k - last) * step >= min_sil: out.append((st * W, (last + 1) * W)); on = False
    if on: out.append((st * W, (last + 1) * W))
    return out

def split(a, n, min_sil):
    seg = segments(a, min_sil)
    if len(seg) != n: raise SystemExit(f'分割の数が合いません: 予定{n} 実際{len(seg)}（音読さんの読み上げを確認）')
    return [a[max(0, s - int(0.02 * SR)):min(len(a), e + int(0.05 * SR))] for s, e in seg]

def norm(a, target=0.08):
    r, W = frames(a, 0.02); v = r[r > r.max() * 0.1]; a = a * (target / np.sqrt(np.mean(v ** 2)))
    p = np.abs(a).max(); return a * (0.95 / p) if p > 0.95 else a

def fix_go(x):
    """第2問の案内：「ご」の前後の無音をちょうど0.3秒にする"""
    g = segments(x, 0.2)
    cand = [k for k in range(1, len(g) - 1) if (g[k][1] - g[k][0]) / SR < 0.3
            and (g[k][0] - g[k - 1][1]) / SR > 0.2 and (g[k + 1][0] - g[k][1]) / SR > 0.2]
    if len(cand) != 1: raise SystemExit(f'「ご」の位置が特定できません（候補{len(cand)}個）')
    k = cand[0]; z = np.zeros(int(0.3 * SR), dtype=np.float32)
    return np.concatenate([x[:g[k - 1][1] + int(0.01 * SR)], z, x[g[k][0]:g[k][1]], z, x[g[k + 1][0] - int(0.01 * SR):]])

def cmd_build(spec_path, work, out):
    spec = json.load(open(spec_path, encoding='utf-8'))
    jobs = json.load(open(os.path.join(work, 'jobs.json'), encoding='utf-8'))
    names, _ = plan(spec)
    CLIP = {}
    for j in jobs[:3]:
        v = j['file'][0]
        for s, c in zip(j['items'], split(load(os.path.join(work, j['file'])), j['count'], 1.6)):
            CLIP[(v, s)] = c
    JB = split(load(os.path.join(work, 'JP.mp3')), len(JP_BLOCKS), 2.0)
    JB[2] = fix_go(JB[2]); JB = [norm(b) for b in JB]

    def utter(v, text):  # 文と文の間：3語以下の短い文のあとは0.3秒、それ以外は0.6秒
        ss = sents(tts_text(text, names)); parts = []
        for i, s in enumerate(ss):
            parts.append(CLIP[(v, s)])
            if i < len(ss) - 1: parts.append(np.zeros(int(SR * (0.3 if len(s.split()) <= 3 else 0.6)), dtype=np.float32))
        return norm(np.concatenate(parts))

    tl = []; marks = []; t = [0.0]
    def put(a, label=''): tl.append(a); marks.append((round(t[0], 2), label)); t[0] += len(a) / SR
    def gap(s): tl.append(np.zeros(int(SR * s), dtype=np.float32)); t[0] += s

    # ---- 本番（令和8年度）の音源から測った無音の秒数 ----
    gap(1.0); put(JB[0], '説明'); gap(0.85); put(JB[1], '第1問の案内'); gap(2.9)
    q1 = spec['q1']; last = q1['dialog'][-1][0]
    for r in range(2):
        for i, (v, x) in enumerate(q1['dialog']):
            put(utter(v, x), f'第1問 会話{i + 1}')
            if i < len(q1['dialog']) - 1: gap(0.6)
        gap(2.9); put(norm(CLIP[(other(last), 'Question.')]), 'Question'); gap(0.9)
        put(utter(last, q1['question']), '第1問 疑問文'); gap(2.9)
        if r == 0: put(JB[4], 'もう一度'); gap(2.9)
    put(JB[2], '第2問の案内'); gap(2.9)
    for bi, b in enumerate(spec['q2']):
        last = b['dialog'][-1][0]
        put(JB[5 + bi], f'{bi + 1}番'); gap(1.1)
        for r in range(2):
            for i, (v, x) in enumerate(b['dialog']):
                put(utter(v, x), f'第2問{bi + 1}番 会話{i + 1}')
                if i < len(b['dialog']) - 1: gap(0.6)
            gap(2.9); put(norm(CLIP[(other(last), 'Question.')]), 'Question'); gap(0.9)
            put(utter(last, b['question']), '疑問文'); gap(3.0)
            for li, c in enumerate(b['choices']):
                put(norm(CLIP[(last, 'ABCD'[li] + '.')]), '記号' + 'abcd'[li]); gap(0.85)
                put(utter(other(last), c), '選択肢'); gap(2.9)
            if r == 0: put(JB[4], 'もう一度'); gap(2.9)
    put(JB[3], '第3問の案内'); gap(2.9)
    q3 = spec['q3']
    for r in range(2):
        put(utter('N', q3['text']), '第3問 本文'); gap(2.95)
        put(JB[7], '問い1'); gap(1.1); put(utter('N', q3['questions'][0]), '問1'); gap(10.2)
        put(JB[8], '問い2'); gap(1.1); put(utter('N', q3['questions'][1]), '問2'); gap(10.3 if r == 0 else 10.0)
        if r == 0: put(JB[4], 'もう一度'); gap(2.9)
    put(JB[9], '終わり'); gap(1.0)   # 問2の解答時間10秒のあとに「これで、聞き取り検査を終わります。」
    y = np.concatenate(tl); wav = out + '.wav'; sf.write(wav, y, SR)
    subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', wav, '-ac', '1', '-b:a', '128k', out], check=True)
    os.remove(wav)
    print('完成:', out, f'{len(y) / SR:.1f}秒')
    # ---- チェック：大きな区切りの無音を測る ----
    seg = segments(y, 0.25, 0.02); gaps = [(seg[i][0] - seg[i - 1][1]) / SR for i in range(1, len(seg))]
    big = [round(g, 2) for g in gaps if g > 1.5]
    print('1.5秒より長い無音の数:', len(big), ' 最小', min(big), ' 最大', max(big))

if __name__ == '__main__':
    c = sys.argv[1]
    if c == 'prep': cmd_prep(sys.argv[2], sys.argv[3])
    elif c == 'build': cmd_build(sys.argv[2], sys.argv[3], sys.argv[4])
```
