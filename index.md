# 🏡 Family Portal 12/04

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 61,610円 | USD: 160.85円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(310.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(120 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">10じ 20ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1uYzhhYnB3UnZoZDBJWTc0OXB1SVp0a3FURHI4dTRoRk1sOWdHNmhXX3MyRUp4bHQzNWxkbVVxNlJDcVFyXzR2bzVkWDlnUWVqQnB2WTZOek5vUUdiaUFaM2FMOWkyTlB6OEhBenp5bVR3S2luWjRzb3pMTGluWlE?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ロッテが小園海斗を獲得 〝ゾンビたばこ〟問題で広島戦力外も…サブロー監督の熱意が決め手（サンケイスポーツ） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMicEFVX3lxTE5tcXpEVGlRa29GQWhaZVZKQ1hVa1c5a2ZVdWVuVl9wTHlkMmVNQVpMWFVEQmVvQW9RSXNCNUtITTQtMlpxSkRic3JtM3hVZ2ZORWx3S1Zrcm1DRmc1NHlreGM1THRjV0pPLVlwVjJmQTnSAXhBVV95cUxOT25MV0tiUDZPdWdxdGpScWNLOFlMZWExZlRGRlVZa0VILUVuc1ZkYVRnS1NRQTd1M2tSYTlYcW54eW9oOVVPQUNnanNZQmV3a2lORW9yd0s0cDFFSWxCck5IVGlReUJEMi1TaWVobndBbFY3SU11dmo?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島戦力外の小園海斗がロッテ入団へ、近日中に発表　信頼取り戻すべく幕張の地から再起 - 日刊スポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMid0FVX3lxTFBROVFtZHpheFhNZ2FXR2FhSTNacldFczcwWjlTZmprYm5DZjFQM01uOHQxSUJqemVnb2k3emVGSkxHbG5wLVZHZ1VTendHM29QT1ZsaHIxUXAtUWtNdW1ZT2c4LWZEOTNSLVpoQXB3cFJORkU3R2l30gF8QVVfeXFMUHgtSXNGU0RkNE9KSE4zelhsMkVxTTJyNXV6NkNFcXV5OTBlSHlRaC1kMS1JU1ZWR3IyTEFKbVJJSUZwcTNGaDBPeEl4bHdpaGF2ZzgyLXQ0N3JnaTBnc0VuaE5ucC02WG5Sa1ViQkVsQ1N2Y2MtaVpyR3o1ZA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">前広島・小園海斗、ロッテに電撃移籍へ 『ゾンビたばこ』騒動で戦力外、米挑戦も検討の末に決断…球団は面談で“問題なし”と判断 - ｄメニューニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMie0FVX3lxTFBjQkUyQTJJOUlIdE9ub09RaVRFXzJOQ2JuYXlyTklNd3pBUzZPaW9PSXVSVUNVZUZLT2F3cm16bGF0RTFNUUVleW9jUWJkY2tUdHhnTGpKS2htSmhNcjItd1lMbk9SZU5TVTM0VGFJOWQ5RXQ2NlF0TGVoOA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">オリックスや広島でプレーした日髙暖己が引退決断 高卒4年目の22歳 今後は野球関連に従事する予定と発表 - 日テレNEWS NNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTFBJN1NiQ3ZNZHBVUW9XMHJ1M1VaVHJMcGRIT2NvMmlDME1VaFQ3cEFsMW5tcnlVb2d6VUFOMTZ1VllGbnpmaEVDaWlScTB4SGJFY3MwbFBlRHpDR1ZRblJVOXBPMm95dS02YmV2b1ZNczNHQVJDbDA0YmRhalkyc0E?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">戦力外＆トライアウト経て「現役を引退する事を決断」 広島22歳が発表…野球関係の仕事へ（Full-Count） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604949?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">赤字のクールジャパン機構 廃止へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604860?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日銀が追加利上げの公算 1.5%に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604967?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">リニアトンネル掘削完了は25%程度</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604953?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">今年の車「エルグランド」に決定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604972?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">変わる郵便局「第4の本来業務」</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604969?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">富岳への不正アクセス 理研が謝罪</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604960?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI玩具 子に贈る前に考えたい点</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604955?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">馬喰町駅事件 AIの画像がSNS拡散</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604900?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">読書記録をSNS投稿 若者に広がる</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604888?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">免許証 様式改定かたるメール注意</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604970?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">在留資格「高度専門職」厳格化へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604883?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">失効免許の流用 10府県警でも確認</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604962?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">消費減税巡り外食産業支援へ 政府</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604918?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">南鳥島レアアース開発 政府投資へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604947?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">失業後の再就職 早期なら手当増へ</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 06:14</p>
