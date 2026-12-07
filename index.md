# 🏡 Family Portal 12/07

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 59,918円 | USD: 160.95円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(205.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(300 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">6じ 50ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMickFVX3lxTE5vci14SjRfS1Y1eXJ1aTRfOU9NY1ZnOEJDVV9LTEdZUXFpV1VYbE9fUGY0TkpVMWRrdkhRSkUxb19CRmR6OGtZbjlVaGEteEE4dFh5Z1Bjdzl6VC1jTG9yTWJLeXBZUjF4bHJuZ1NUaW5GZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市の原爆ドーム世界遺産30年「感無量で大きな喜び、次世代も平和へ努力を」 - 読売新聞</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiX0FVX3lxTFBrOTBrX2dNS1lxMTZxUEFZVFlvYmpUYnJ6elUtUFpiNG1rVmF0V3R2bHg1VEYwMUtZcHItME5QSHJCUlJQSGNfS05lMFA0azlud3N3YW9mMVN6RlhGMXRz?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市「エールエール」「シャレオ」改革へ補正予算案提出 - NHKニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiV0FVX3lxTE9Vd0tXbkRGVC1HbnZqT0JfMkw5NUZLMHhNZGF1SWpkQjVzNVQxejNMYmsyYUFXR0hJYjhoZTlTblU1Q1BYLTJoN1R5QnpDTnNVLXdoZXpTZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「土砂崩れで車が通行できない」広島市で大雨による土砂崩れ けが人・建物への被害なし 広島県内ではあすにかけ局地的な大雨の恐れ - TBS NEWS DIG</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1xbVMxUlhkRVlaZUEtbVM4LUJMdzZ3MlM4cjJRWkZQVVExLVptZ0I4bDAxOURPNzR0WHhIWnhFMUQxTmNRMlRvdXhMX1VlNl9kNlFNM0swQkNnek03aUtWQjBRanFjMHFmbWpJeU1yUXZRY21BVERRY3JBSml2SnM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">未明から県内で大雨 広島市内では土砂崩れも - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMihwFBVV95cUxNVUY0aEh2UXR1MEhpcUdrVG5Yam9zWEFqQmxvYXVmTWlFNGZ5Zm5UUThhQmpPamRkQmFKQVFOajJocllyUG9mcVhBQUtoZXZyUldXY3lGV1diWlZiMnZrY093LWUtWC1reFdxVmZYbHQ2YnhaZzR2NF9NZm5CSXNQT3poRk8yQWc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">7日は夜に大雨の恐れ 土砂災害などに注意・広島（7日午前10時20分放送）（2026年12月6日掲載） - 日テレNEWS NNN</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605253?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日銀 1.5%程度に今月利上げへ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605336?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">私鉄駅員への暴力減 対策効果か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605309?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">三菱自 ダカール・ラリー復帰検討</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605341?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">パチンコ店 大手と中小で格差顕著</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605324?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ローソン なぜ値段変えず毎回増量</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605322?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">闇サイト「楽天会員情報」流出か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605274?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「人間証明」実用化 AI悪用に対抗</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605210?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI大手2社 ネットの脆弱性に声明</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605205?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">建設や医療にAI重点導入 政府案</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605144?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">歌声のAI模倣検出 YouTube新技術</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605342?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">九州北部 再び警報級の大雨に警戒</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605313?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">外交機密の管理 米英並みに厳格化</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605300?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市内閣支持率55.5%に下落 JNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605264?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">共産が綱領改定へ 志位氏語る狙い</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605339?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">旧統一の後継本部 9千万円の4LDK</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 11:56</p>
