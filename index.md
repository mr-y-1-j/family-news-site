# 🏡 Family Portal 12/10

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
  <span>📈 日経: 59,814円 | USD: 161.07円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(175.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(300 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">5じ 50ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE83ek5Tb0dpekRlME5hZ1hvc2o1UVBLX1g1Y01ZTE9CSWxwTlg2V2p4UkRtMXJLNXFlRlcySVlsTkNyWlJ2RTkyMHhBTm5EOEs4eWhPT3lDRzhmLU92eTI0S0FYTmJGRkZoSl9YSDNhdFQ3T0hHMkYtcS1xV05rZVE?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【ピューマが引っ越し】子ども2頭が広島県と愛媛県の動物園へ出発 岩手・盛岡市動物公園ZOOMO（2026年12月10日掲載） - 日テレNEWS NNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiZEFVX3lxTE1nVGd3WWJjMFJLckFBOHZtUUVkdlRCQTJXcUl3VlVGY0Z2V2pKbnhZajFMMjB6d0VnMVdGV3UxQ3cwRTZtc1Y2WkZKNjBxMUE3bHVHeTR6c1ZRazVMTklDbzlwazY?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【寒気南下】来週山地で雪の可能性 師走並の寒さ 体調管理に注意（広島天気） - TBS NEWS DIG</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9lTVZrNHVSQ1ZuWkhlWEhsMXZpQTN2dWFmY1pmck81SnZyTXR5WW8tVjFvWFdGVUI1aFlIY2g4MWdNUzk0SnBWSWhqTkRGdFBodUFIby1FckhGOGdRa0tuV203TklFLVFSY0Z2cXFoUFI4UWpiYlZNZGhnVVEyeFk?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">振り込みによる被害がいまだ主流 大金動く時期を前に郵便局で振り込め詐欺の防止訓練 広島（テレビ新広島） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE93ZnQ3eUtBYkhfZ2JLQTBkbFNsM2NuazZPY0tmYXFqbWFQVVUzN1JzUGpLeUZobEo5d3FfOTYzWEFTMWY2ZlRsREhfbndhOHRreDNra1JRbG9nVzd3YXBmVVBEYkQ2UEhRUlM1ajFreXQ1U2lnM2ZMNjN2RjBpUWM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【速報】死亡した２人の身元判明 歯科医院の男性医師（67）と韓国籍の男（85） 歯科医院の発砲事件 広島（テレビ新広島） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiZ0FVX3lxTE4xd2Y2NVVKMDlWN2JxSVp6Q0ttNzM3LUlOSTB0NVg2MXdhaTZ5WXEwZlVPQnFJM3BfQ3hnNFA1X2VvQVJPNlJsTHNSX2V0bkRGbjNFVXlqVHctOHhUdVpOQlVxMHFrR2c?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島の歯科医院発砲事件、治療めぐってトラブルか 男は予約せず来院 [広島県] - 朝日新聞</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605653?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">米FRBが0.25%利上げ 今年2回目</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605705?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">積水ハウス 9年ぶりに社長交代へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605697?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">国家公務員にボーナス 平均78万円</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605690?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">スギ薬局の課長が死亡 労災認定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605746?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">くら寿司純利益 前年度から49%減</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605736?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">国民民主HP 攻撃受け閲覧できず</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605617?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Claudeで暗号解読手法開発 禁止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605564?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Google 画像生成AIの新モデル発表</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605537?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">5秒で声盗まれ悪用 音声詐欺脅威</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605571?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">テレビ専用インスタ 日本でも提供</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605657?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">安保関連費「GDP比3%」の方針</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605678?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">拘束記者の母「とてもショック」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605679?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">足利事件で無罪 菅家利和さん死去</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605681?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">連合会長 立憲系の再結集に期待</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605720?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">犯罪被害給付金 性差解消し増額へ</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 19:01</p>
