# 🏡 Family Portal 12/05

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(167.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(210 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">5じ 35ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE1WSndMLXpkMHlWMHJrT2lOZ0s1cUtjdmNkaFlEZXZkYWc3UTl2Vzh2eVdHeW9sdGc3WUtVSWl0bF9nalEtNC0zaW82WWxYTl9xa2R5UjliYTlDdw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島道の広島北―西風新都下りで通行止め - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9BOWtTa09pSTM3N0xTRGtnTHprZi1yNEtrZ3JsY1RqNkJsR0lWdFJwME0xVlZkZWx3YU52WmdQVXlTSEY2dFJLVUpxQlkzdXNQU2V3M2M3dFowcmU5Z2huRlZxcFVRSFk?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">長野・広島・沖縄の若者と戦争と平和考える 発案した長野県部長 - 朝日新聞</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9xTFdsRjdTZVliQUJRTWVYcXNHWVdpeTRCZFQ2QnU5a1FzUDlSVWtUNVlMdTB3WnY2TEpLdEJmSFR2RHlPUWNjWG9LejVZQkk5WUF0TDlQT05fR2VHT2VEVmVick9NWlNacWxkRldKb19ERVdadWNSX3RzYU9OTms?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市内でイノシシを捕獲（広島テレビ ニュース） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFBhcXNsLXplQXd2ZHNvVkd1NEg3RGhyNl9qaE0xSGZNN0dldVpxR2VIX09yZm5VUHZaZ3Z3R2FFbFlfV3JHWHlfdlY5cHJtWmJXVm9IUlVXSU5MQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【事件】広島市南区、イノシシに男女が襲われる けが人が複数との情報 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiaEFVX3lxTFBtamd1SmRDNGVzRHM1SlJvczJBbGVzRjhLTjZGODZMUTdXTU5JY0ZTejlWTlFpTVJjWEdfRnlTY3RwN25kbUJOek1hYXBNcm1ya01YV2RSVVFpR180S2pRcXY4M0RXTkZ20gFuQVVfeXFMTlViT3F3SFE2bzBhS2ZRd0RnczM5dm1LZmRTNTdmRnJhNWtOX2ZIVlAxdHk5WGpZbGhQcnZTZGx4UG5rVFdRc3RueDI0NU4yaXhWX2ZWVDFMdHYtNnFmLWhUMUV0OENoTDE4R0hfbUE?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市内でイノシシを捕獲 - Infoseek</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605107?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ホンダ社長に49歳の四竈氏昇格へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605081?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">建設業界の退職金上乗せへ 厚労省</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605085?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">万博建設費 当初比で計464億円増</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605096?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">NVIDIA 四半期報告書の提出延期</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605053?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券 情報漏れで被害補償検討</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605071?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">企業などパスキー導入 国内120超</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605057?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">LINEヤフーで情報流出 最長7年</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605001?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">SNS「年齢制限」見送り検討 なぜ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604969?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">富岳への不正アクセス 理研が謝罪</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604960?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI玩具 子に贈る前に考えたい点</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605073?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛費総額 首相来週にも表明へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605086?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">簗氏 26年衆院選でも運動員買収か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605091?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市氏への個人献金 3年で3.5倍に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605077?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">若宮氏 落選中パーティー巡り釈明</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605046?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">国民民主党 浅野哲副代表を処分へ</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 12:11</p>
