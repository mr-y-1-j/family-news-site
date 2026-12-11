# 🏡 Family Portal 12/11

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 57,565円 | USD: 161.25円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(210.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(0 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">7じ 0ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiU0FVX3lxTE5ERWtyeDdjaDhMVlpfVEU2d01ZVUY4VXM3dFJEbzZ6eEJ0bDJUd0xfUUNsaEFPN2h0aU05ZEtVb0pONzBmUzJ4WkktMmRJX2xtY0w0?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">挑戦の連鎖はいかにして生まれたか─広島が仕掛けるエコシステムの現在地 - IT Leaders</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiV0FVX3lxTE9mSGF0cFlDQUxqaENYMTVJaDM5UWhoeGhTa0tCcmtIbVVLVDlWcmdFQ2wycXNiZUtjT2RfSG1pOU4zeWlOMDJiOTdSZ1hlOElDbGNDdm80UQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">放射線影響研究所＝11日午後、広島市 - 放影研、研究棟内部を公開 移転前最後、実験室など - 写真・画像(1/2) - 西日本新聞me</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5JamJwNzhqN0ExMV9jelFIT2RNbEo5eEMxU0F0MlZFMkh4Z1FTV1VWZFY0N2VyMk02aUtNNGZYR1FzaUdJT2FVYnduR3M2aW1wRExUZVZieDNfYlRncWtqeDdVZFd2dFVxRWRoYkpIWHZHaGlxcWNNb1ZuWVktSTg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島の歯科医院での発砲事件、治療を巡りトラブルか…予約せず来院しやり取り（読売新聞オンライン） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMid0FVX3lxTE53RG1iWFRpVkE1VjlKMmVFcTRHREttVFJsOHZvUjFNbENsaHpncUtLNEF5T2JPMUtIdWFjSldjMXlGdHZwWWpLdHdCUGZqVEQ0UkhvOEQxU09BVWtoOVl2SUZrU2JQSnE1ekZNUnZVX3hYaG90bTFn?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">やり取りの声徐々に大きくなり、発砲音で駆けつけると容疑者が…広島歯科医院2人死亡事件 - 読売新聞</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5rbTRKWkZHV2JlTjExSV8tQzY0aFA0b0xWb0VjYXdxNmh4OEFrLTRETTdORkRWVHFKUDQ0ZVVLdGw4dDlabGg1MGNRNkxRak9mVVlMYl8yR2haVEtwYnhGRV9udlg5WHVlX29TRk1vUTE3a21DVVlxSGFKZjVyaGs?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【続報】広島市安佐南区・歯科医院銃撃事件 着衣に拳銃を隠して来院か（2026年12月11日掲載） - 日テレNEWS NNN</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605864?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券 漏洩で見舞金2000円相当</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605883?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券の情報流出 集団訴訟へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605874?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">東京インテリア 取適法違反で勧告</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605784?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">就活前倒しへ 選考3月、内定7月に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605852?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">大量の懸賞品が未発送 講談社謝罪</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605861?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">路上プロポーズ映り 世界から祝福</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605806?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券 情報最大163万件漏えい</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605808?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">MS製品脆弱性 政府更新呼びかけ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605773?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">SNS発達 芸能界「禊」働きにくく</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605772?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">全銀協 借り入れ情報など流出か</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605882?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">消費減税法案 参院特別委で否決</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605871?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">13-14日 九州など警報級大雨恐れ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605778?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">安保関連費5年総額80兆円超 調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605845?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">私的訓練 小泉防衛相「強い怒り」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605879?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">東大「国際卓越研究大」に落選</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 20:13</p>
