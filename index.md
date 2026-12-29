# 🏡 Family Portal 12/29

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 60,449円 | USD: 162.71円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(75.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(180 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">2じ 30ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMihwFBVV95cUxNR2dNVWpFX0NiZG91eHBrSkJfcmpfYXVwX2VFaHM5TFV1b2FSRzdHQV9mRlhHVVZ4RkQzY0xRRlFpaTRTbWRoeDV1dFVCLUsxMWswNXdJblFFbEh6OXp4SU8yUVJZdGxUc1g5MmlrcF9iX3pzbWppc0ItZUZJb3JMSTJGT2lTdXc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">年末年始の帰省ラッシュがピーク JR広島駅は朝から混雑（2026年12月28日掲載） - 日テレNEWS NNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5OR3BtLXpISWZfb1dVOGlxR3dOcmxPYTZUU3dmNkE1eGptOG5QRTNZYW1lblJ2bjUwMXlycjNkejBHNjQyV1JsNHRTMEdreTlyeTRYcHRvellrRzZzcnFrSTNqMEFLRi13Mjh6RlJtc3FxY3IyWVVaT3ZmYllXYXM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">JR広島駅 帰省ラッシュピークに 下りの新幹線30日も混雑続く（HOME広島ホームテレビ） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiTkFVX3lxTFBfY3hFX0hmMmhfYnFINU9wa1RwSTZTS08wUUNnZnRkVzVzOFJwUkpDc25taWNXMl9HX0ZVeGd2SWlNa3o3Zi1PQVRTRFA0Zw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">年末年始の帰省ラッシュがピーク 広島駅 - FNNプライムオンライン</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFB1MWpITjlibWEtZF9GT0hZU1Bnei0zelZjNE9qTi1EYU5hdUhMRGllamlHQmtpVnhOTzNuUmpWYUJ2Y2gzd3RLMUlKeXhQUWE4SXRoOEkwMGM2UQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島県内の官公庁で仕事納め - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1fSVNPTEx5NUNIdmQ3OUtwNy1BQkRfZEF0MEppcE82ZlB3WHZFVnJFODdPLVUwRkgxRExGWENycmFHaXBLUVIyVHowSGR3Nm9jOTRUa0VQRkpReURnakJuaExDX0lmeWZjQ1pCWVhCUzFlOUdNUnR6dkpxZ3hoMU0?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島県庁でも職員らが大掃除 ２８日は官公庁などで”仕事納め”（テレビ新広島） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608022?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">食品値上げ 来年1-4月に4919品目</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607919?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">LNG船の国内建造再開へ 国が支援</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607929?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">麻生コンクリ 福岡市が排除措置</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607999?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">コミケに長蛇の列 45万人来場想定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607968?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">宇宙での建築事業始動 竹中工務店</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608010?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナポータル1/4朝まで全て停止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608007?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">サイバー攻撃で漏洩 今年8.7億件</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608004?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">古いiOSを狙う攻撃 広がる背景</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607959?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">政府 資料や個人情報6万件流出か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607953?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI性暴力 18歳未満時に3.7%被害</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608020?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">キューバ邦人約40人 全員安全確認</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608015?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市首相 つかの間の冬休みに入る</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608016?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">元日から寒波襲来 厳しい寒さ続く</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608002?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛相 Xで訓示投稿「深く反省」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608008?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">閣僚2人目辞任 高市政権に打撃</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 13:03</p>
