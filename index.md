# 🏡 Family Portal 12/12

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 57,565円 | USD: 161.56円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(272.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(30 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">9じ 5ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE1oVXZ2Ql80RDMxZGVIRE9acGRUaXdkbFN6UFdFa0Y4N3F5NDdXU0xSaHdTSEpUNmh6MU45MlNRM0VnanZqMzFqMnExZEduMGRzVnE0VXpsOGJTQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【続報・火事】「初期消火に失敗した」と通報 広島市安佐北区口田南で平屋全焼【動画あり】 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMihwFBVV95cUxNSExtN1YtMDlaLTRJcEl2dzhGMnM5Nko2Yjh2N056RHF2bVc0a1YzMTJEeXNUQk5NaDlNclFheWtqaC0xeFpONDFZN2N1QWpIWU9uUlpHSi15T0kyd3AyYXluSml6dkh1SUY1QlVMbDBia01BaHZiUmNlQnlub2c2bHZObEtERlU?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【続報】広島市安佐北区で住宅火災 「火が噴出している」現在消火活動中（2026年12月10日掲載） - 日テレNEWS NNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE41ZVJMbGhNZUo0RXBmbVdfN3VFSE4zbGRKUHYybm45LUZIQjRDOThRaHlnaVc0eUZnVFE5TWJNUjFIVHNpTXh5NGZWRlItNlJXV2ZkYllZUDJfd2dLcnZYbExlNHRVRFF2cl9DYW8zVmI0ZXh3M0FseHdIeW1ZNHc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・森下のFA人的補償は…ソフトバンクのプロテクトリストを徹底予想 投手の“プロテクト漏れ”は？（ベースボールチャンネル） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiX0FVX3lxTE1ya3U0RW1zQzdQRGJaeE1wUng1dGdJV1FTNURaNTByTlZPRmtKUlBpMjQ4WmJ6R1VEZnNwVWJ0THVUTmt6SnQ4YXNnOHg5RC1TM3RhTmFNOVBGU2ExbnBB?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島からFAのソフトバンク森下暢仁が入団会見 「福岡には…」と明かした移籍の決め手 - 西スポWEB OTTO!</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiV0FVX3lxTE4xX0k1SkI3WnRlWHRWSURxcWhNWUtRSTljTGxwUU9BWmJWbUNNeDlLSnNlMjg1MDRFeERveXNsVTlzZG1xU2ZSTng0dmw3MFZta21aX0R2WQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">森下暢仁「チームのピースに」 - 広島経済新聞</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606003?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">賃上げでも生活苦 見えない負担</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605951?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">旅行業の倒産 前年の1.4倍に増加</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605934?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">減税控え 食品値上げ前倒しの動き</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605976?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券 露呈した事後対応の不備</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605993?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">箱根駅伝シューズ競争 ミズノ逆襲</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606001?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">若者8割生成AI利用「大事な存在」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605861?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">路上プロポーズ映り 世界から祝福</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605806?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券 情報最大163万件漏えい</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605808?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">MS製品脆弱性 政府更新呼びかけ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605773?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">SNS発達 芸能界「禊」働きにくく</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605974?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">13日～14日 太平洋側で大雨の恐れ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605950?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市内閣の若者支持急落 JNN調査</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605916?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">臨時国会 参院自民の力不足あらわ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605913?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">政治優先の防衛費増額 対米配慮</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605897?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">5年間の防衛費66兆3000億円 首相</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 20:33</p>
