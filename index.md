# 🏡 Family Portal 11/30

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 59,465円 | USD: 159.47円</span>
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
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1pU21xeUJFcDVYN0w3a3ZkZFBYTHc3S2Y0ZUw2QkpySEVpUzBJS1d2TWRVYmp0NDBFclhKZkdLQjF6ZVpnbFlXckdSWjc0YzFSWW5BTnBPdlduTmN1NEJFcVRkVmlTa3cxeGxqc0RORG50WmFwMjR2S3NXOEszX00?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ＦＡ権行使の床田寛樹が広島残留決断 広島選手初の宣言残留 表明会見から２３日、中日が４年契約提示も 森下が移籍決断の中で朗報（デイリースポーツ） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFA5LWdnZGJMWmdzYTBPeXh6TnJEOF9KNmVjMGkzSmVQeUI0Q1ZlTmxJcllMR1QtQjhRTWRNUmtoVUZhT29QS2NOTGVuVUJXYVFDVmxybGtDVFJhQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">カープ床田寛樹が残留へ 坂倉将吾はロッテ、森下暢仁はソフトバンク FA3選手の去就判明 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiXkFVX3lxTE9STUFrTlg5bWs5bEJpVnB0SWZ4YmVobVA1T3JHVTlVcExLX3hCcTdqYjJNWVdUU25xTVliWnU2ckF0M280MFRFVWZubHNGb2hPemxzTmdqRU1kVWp5a0E?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ＦＡ床田が広島残留表明 通算６５勝、中日に断り - 沖縄タイムス社</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMicEFVX3lxTE9vWTFDc2VRN3ZXRzZ4WVk3MmstTWdkYWgyV1hVYnk4NmliRTg0S1MtNksyX3F1LThNNlU2U0ZYbng2VWlaV29hbXZiNU9FcXhaeEtOeHBXQmdvbV95eDhsX1I3QnBiMGpCYjdZcXFlbUTSAXhBVV95cUxOMDBZc3RBUXdpdFFwaGFySWRlS3dZQ0hoWDE3TTB1SnhUdVdRdGNTNUptXzgzc0VwQlU4dHNLNVVfYzQycnpVNGFZY1V3bndTZ0FMTjNFSmpuTnktQm1WeDJmZWJXbzhHbmtZOVBMcFZjTVljU0ZwS0Y?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【ロッテ】広島FA坂倉将吾の獲得を発表　サブロー監督「チームを引っ張ってくれる存在に」 - 日刊スポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9EMW5paUhZSzFEeTlhdld2bzEzZG5vaTRUQkt5cXNLWlRTNEJOc3JLSThpTHhnbU1qcjhiZ2RLN0kwU3d2azlQc0ZEMi1xdUdleWZhZkpYd1A2OXI1N0hDcXZ4bHlsMTJ1NWw2MHZWc09lcmxZZW9IMU9zOUpxbzg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ロッテ 坂倉将吾捕手の獲得を発表 広島から国内ＦＡ権行使 サブロー監督「チームを引っ張ってくれる存在に」と期待 今季年俸はＢランクか、補償発生（デイリースポーツ） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604515?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">飲食料品 春にかけ値上げラッシュ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604462?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">首相会見の分析記事 朝日公開停止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604401?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">TOTO 半導体ビジネスで急成長</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604503?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">昭和HD 会社更生手続き開始決定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604521?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">iDeCoの掛け金上限 12月から拡大</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604502?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">炒めロボット 中華料理店で広がる</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604473?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ゼロデイ攻撃 AI悪用で拡大恐れ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604470?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「ダークパターン」手口 識者指摘</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604427?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">東京コミコン謝罪 手数料過剰請求</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604419?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「ドパ親」自覚 スマホ離れられず</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604493?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">空自の輸送機に長射程弾 導入へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604454?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">内閣不支持率が支持率を逆転 毎日</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604519?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">文科相 同名パーティー25年に8回</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604483?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">文科相「辞任すべきだ」63% 毎日</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604485?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">秋篠宮さま 皇族の定年制に言及</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 12:00</p>
