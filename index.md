# 🏡 Family Portal 12/18

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 60,809円 | USD: 161.32円</span>
</div>


<div style="margin: 20px 0;">
  <iframe width="100%" height="315" src="https://www.youtube.com/embed/videoseries?list=PLKeSkfHhKSzLQqP7Rz5z25kMs726xU5p-" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border-radius: 10px;"></iframe>
</div>


通信エラー: Expecting value: line 1 column 1 (char 0)


<div style="background-color: #fff0f5; padding: 20px; border-radius: 15px; text-align: center; border: 2px solid #ff69b4; margin: 20px 0;">
  <h2 style="color: #d63384;">🔮 今日の運試し</h2>
  <div id="omikuji-box" style="font-size: 50px; margin: 10px;">📦</div>
  <button onclick="drawOmikuji()" style="background-color: #ff69b4; color: white; border: none; padding: 10px 20px; font-size: 18px; border-radius: 20px; cursor: pointer;">おみくじを引く！</button>
  <div id="omikuji-result" style="font-size: 24px; font-weight: bold; margin-top: 15px; color: #333; min-height: 40px;"></div>
</div>
<script>
function drawOmikuji() {
    const results = ["🌸 大吉！", "✨ 吉！", "👍 中吉！", "🍩 小吉！", "💪 末吉！"];
    const emojis = ["🎉", "🌟", "🍀", "🍫", "🔥"];
    const randomIndex = Math.floor(Math.random() * results.length);
    const box = document.getElementById("omikuji-box");
    const resultDiv = document.getElementById("omikuji-result");
    let count = 0;
    const interval = setInterval(() => {
        box.innerHTML = emojis[count % emojis.length]; count++;
        if (count > 10) { clearInterval(interval); box.innerHTML = emojis[randomIndex]; resultDiv.innerHTML = results[randomIndex]; }
    }, 100);
}
</script>


<h2 style="border-bottom: 2px solid #ddd;">🎨 アート & キッズ</h2>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 15px;">
  <div>
    <div style="background-color: #e8f6f3; padding: 20px; border-radius: 15px; text-align: center; border: 2px solid #1abc9c; margin-top: 20px;">
      <h3 style="color: #16a085; margin-top: 0;">⏰ いまなんじ？</h3>
      
    <svg width="200" height="200" viewBox="0 0 100 100" style="background:white; border-radius:50%; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
      <circle cx="50" cy="50" r="45" stroke="#333" stroke-width="3" fill="#fff" />
      <line x1="50" y1="10" x2="50" y2="15" transform="rotate(0 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(30 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(60 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(90 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(120 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(150 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(180 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(210 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(240 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(270 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(300 50 50)" stroke="#333" stroke-width="2" /><line x1="50" y1="10" x2="50" y2="15" transform="rotate(330 50 50)" stroke="#333" stroke-width="2" />
      <text x="50" y="23" font-size="10" text-anchor="middle" font-weight="bold">12</text>
      <text x="80" y="54" font-size="10" text-anchor="middle" font-weight="bold">3</text>
      <text x="50" y="85" font-size="10" text-anchor="middle" font-weight="bold">6</text>
      <text x="20" y="54" font-size="10" text-anchor="middle" font-weight="bold">9</text>
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(352.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(270 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">11じ 45ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMie0FVX3lxTFB1Y3VNZ21LanFTYVFMVldCYTgxZjdLVUxNUHFqLXdhQXZmVmdJVndUWnkwclZLdlI4QzBYVUxweWZZQWw5RUtyZE9iVnlmMTl4cDluNGtHS3Zsb19vWTVUdklhcUtTNGVmTEpCN2o3dTNxX0NwUXprSFNzOA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】現ドラ移籍の泉圭輔がカープカラーを身につけやる気満々「連絡をもらったその日に買いました」（2026年12月16日掲載） - 日テレNEWS NNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMicEFVX3lxTFBvWDE3YWFGVTN3VERnbzRhR1lYdURWcDBZQktzVVZqaVM2SGZCRDRGOVBGSHZ1VjJCSTdFUjRxSHUzNFBaQXNTcXZpRFQ4U09xTEJPRlpiSWswWE56OERjWUpYdl8wZEk5Ylh2d3NmOVXSAXhBVV95cUxPaGdVMnBjTkZJRFVvYldnNXJFZm5YcmZMOG1ieWhrdEIwaFhnOXBqYW9sdHNyUE90XzJRdjNUd3pKVzVIU2RlWlZlQ2FUQ0Q5QkFYUzBKUFdoQVEtRWFQRUMtdnFLb1RRZjJTdi1PVm5jXzdrMkIzY28?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】「萩の月」「鈴懸」に続き「東京ばな奈」　泉圭輔が球団オーナー＆関係者、報道陣に持参 - 日刊スポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiY0FVX3lxTE1MSUItT05WeE03S0lNaTRJT3pRclY4b0x4XzV3eE9LVWhRRmNaN0J6bEsyNGlaekM0UHV4ZTlWNDdZRkJadjlTdEt3dk5WS3NiNWswVmhrZzlfWTl1dTdVbFF4SQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">泉圭輔「一試合でも多く」 プロ野球・広島：時事ドットコム - 時事ドットコム</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE40ejhWelFYSVZvSFFRSWFqTmxMdkVzalV0ZDBrTWZaZVVtTkJXVUczZW9Jbl9SVjJGWm9ja3VLWWxoUVRBNDIxaEJWaXpFdGlhNnppRjNmbWVZZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島大学で初の女性学長になる田中純子さん、パワフルな情熱家？ - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE42NnVMLVZIRzQ3Nzk5M0F4OV8tU0c0cmh3N2JlV2JWVHpsdklPTTIzYjhlMTBrVmNTeXdBbzYxaUozeHRmbjlpR0FuTHVNVXQ1Ni1kUE1iSVVuWGlhQWx2c3JhUjYyT2RsVGU1azBXdi1Belc3TTVCN0FadFBrUTg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【速報】広島大学、新学長候補に初の女性選ぶ（中国新聞デジタル） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606618?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ECBが0.25%利上げ決定 今年3回目</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606572?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">個人金融資産 2522兆円で過去最高</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606533?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">羽田事故 一部乗客に指示伝わらず</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606588?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">新型パジェロ発売 7000台超を受注</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606633?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">玩具商戦「キダルト」層に存在感</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606623?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">EUがTikTokに巨額制裁金3300億円</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606614?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ローソン 調理ロボ50店に拡大方針</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606575?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ドコモ通信障害 欠陥とミス重なる</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606581?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Google制裁金1600億円支払い合意</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606549?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">建設業界のAI 若手成長どう支える</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606634?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">関東で寒さ和らぐ 20-21日は雪か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606651?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛相 監察で私の責任も明らかに</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606626?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">死亡の3尉「生きて帰る」とメモ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606613?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">隊員逮捕 陸幕長「重く受け止め」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606652?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日本 ウに5600億円の追加支援</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 10:03</p>
