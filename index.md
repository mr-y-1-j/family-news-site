# 🏡 Family Portal 12/01

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 60,356円 | USD: 159.74円</span>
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
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5iT21USWJvbFRjeWRGRWdNTTAzWExqajViSW1TVVRJQ1JCVV8zOTdIZEZlU0pGbVEyVjN6V1lITDBxRnRlaHNJMnd5c0l3a0lqMXBBSjdlTkxsT29FRDZya0xPSThhalVQcE0zY3c1cDFBUnBxaEJ1RU1jNnQwb1U?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">FA床田が広島残留表明 通算65勝、中日に断り（共同通信） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFBuVlNHS0VDYW90M3RLaTBDNjNVZ0NCTXpZa0Z2dHdOMmdDNmVwbjZRdnZpV2V6ZV85a2pEM1pLX2pqaHZSQjJxNGFwbFFRRUlldDRrclUyMThLUQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市中区の吉島小学校で日本舞踊の学校巡回公演 伝統美の魅力に触れる - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMihwFBVV95cUxPS1lQUHdtZFZOaFFXSi1MYV9jU2FFNVdWMi1ldHlHVkl4UW9kdDlISENkSWtzNGo0ckRrWUo5VnNqa05yTnQ0WDQwUlhEYU1mZzM1SFBBR2ExWFhaQWNhOGtSTW1DZnFyY0k0ZVk5dWlzTjNJLVNITVZYUGVBRXI4elVmc3JLcTQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">きょうから12月も季節外れの暖かさに 広島市では136年ぶりの記録更新 （2026年12月1日掲載）｜広テレ！NEWS NNN - 日テレNEWS NNN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFAwUTdPb0J3dlB2aXZaZGdacVJJb1V5dk0tc1dZOElzekI5YmhfdVcwSDhkbHhlVnRyYVZhc2kybmVEenRPUjNYVFJrMy04aExDTVJnak1uZTIwZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市中区で街頭パレード 暴力団排除訴え - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1DQ2hoTWwwQldFa2pDa1dqS3gwbmVTTEVVdTVvWDJMTzMzOFU4T2ppLVh6cnQ1bktGMmd4bXRpNTRCY19DU2dLeXlfRnd3TWpqZGVuRFk4X2x1VGVOV293LVUzakxWM3p6eHdVTDJ2b2RwMmc5NTR6eGNwTFJEazQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】ロッテ移籍の坂倉将吾が退団会見「不安も寂しい気持ちもある」「挑戦したいという思いが一番」１０年間プレーしたカープに別れ（スポーツ報知） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604687?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">食品スーパー苦境 25年度3割赤字</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604698?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日産元代表取締役 一部有罪確定へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604634?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">NVIDIA AI半導体の輸出管理を強化</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604604?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">住宅ローン変動金利 2行引き上げ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604693?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">コメ値下がり でもモチ値上げなぜ</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604615?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">首相のX 著作権者の許可得ず投稿</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604578?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AIが暗号解読のうわさ 懸念広がる</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604502?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">炒めロボット 中華料理店で広がる</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604473?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ゼロデイ攻撃 AI悪用で拡大恐れ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604470?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「ダークパターン」手口 識者指摘</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604676?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">衆院の定数31減法案 衆院を通過</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604704?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">第3子以降に1千万円案 首相は難色</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604601?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">第3子に1千万円案 萩生田氏が苦言</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604674?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">内規違反パーティか 木原稔氏否定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604651?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日本版DBS改修困難 新規開発へ</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 19:15</p>
