# 🏡 Family Portal 12/06

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
  <span>📈 日経: 59,945円 | USD: 160.93円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(162.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(150 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">5じ 25ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE1aYmUzcFhjX2JVVXA4dmRBNk0xSkdua0UtS0VNNFdneTZTSlJPUjVBS2d1bUpFcUc4TmVrY05UcngzVzU1anZhTUhzTDB0MWF4OURsdFRJSkg3dw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市が30年ほど前に送った「平和の鐘」、進む音楽交流 連載【てくてく大邱歩き】㊦ - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFAxanVBZzBOLVl6OS1BVU4xYmhaaVlmb3ZITWF1cG13aW9NQ1NrRENERlhfd1k4SzJfc2VoYVFGRjVSWVQwMkd3dUZXRjZKREJJRnhmeEtXWEZIUQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島の私立中学校で広がるプレゼン入試、学力とは別の物差しで希望者増に期待 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE8yME9mQkRfWjNsYzJrNm1neHNQMTlWZzFvcTZ4aDFLc2YzUS1TTng2eFR0NFNRSndoSjRhemZWTGxsbDFxc2tGMnVOUVlFWFRYVEdMTC1heTVURXJGMHZ4U3ZGQUowN3YweUZ4WjBoZDljdFVKMDZlZUh6VzFKem8?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【速報】広島市安佐南区で土砂崩れ 住宅地近い生活道を塞ぐ けが人や家屋被害なし 周辺は車両通行止めに（RCC中国放送） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMijgFBVV95cUxQak9TVUVGSE93ZkFXWTJsTnBOUG9VdEFkSi04VmF2RTZibkRrNDhxa0ViZ3RzUzFNOU5BUUVpM2ZaZWkzVnY5b2xGUXlZSHJJbHVpWkxkTmxmYWN1UC1hNi1xeTdXSTlhQ1VGQWZEdUhUcFMyMk1qRXprUjVpUlZud2xtem1oS0tYWWhjdnZB?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【速報】広島市安佐南区で土砂崩れ 住宅地近い生活道を塞ぐ けが人や家屋被害なし 周辺は車両通行止めに (RCC中国放送) - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5FMnc1MDRoRjhQUlE2OTdLXzNfUGc5bEk3QWd5SDFJS1FEcS14d1FOeV9DOHV4TXlyQkVLaFpCcGc3VVl3SnV3a1hNS2FlSlM2QktUOEdvbm51WDlsODRvVVRsX1EtMDg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【速報】広島市安佐南区で土砂崩れ 周辺は車両通行止めに | RCC NEWS | 広島ニュース | RCC中国放送 (1ページ) - TBS NEWS DIG</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605174?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">大型クロマグロ漁獲枠 25%増決定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605107?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ホンダ社長に49歳の四竈氏昇格へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605137?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">エヌビディア 内部統制に重大不備</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605203?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">老舗かまぼこ製造 倒産廃業相次ぐ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605214?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">西成の病院で看護師一斉退職 真相</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605210?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI大手2社 ネットの脆弱性に声明</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605205?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">建設や医療にAI重点導入 政府案</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605144?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">歌声のAI模倣検出 YouTube新技術</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605071?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">企業などパスキー導入 国内120超</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605057?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">LINEヤフーで情報流出 最長7年</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605221?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">九州で記録的大雨 午後も厳重警戒</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605175?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">裏金議員 パーティー再開が相次ぐ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605188?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">安保関連費 12分野に拡充へ調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605116?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">美容医療巡り財務省提言 医師疑問</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605155?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">首相 公務含め普段はメイク自費</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 11:51</p>
