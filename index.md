# 🏡 Family Portal 12/13

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(22.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(270 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">12じ 45ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE41TEdvOE42emdXYjM5czl1SkpqXzFNc21jZklKWXBaMzR4NlJZcDIzS1ZEd0pMREFBellBeGwzTGM5bzZ1OThnNE9FdFRTb3doV200ZWlvWkdKbUN3dl80LU1iQnc4NERJRW1zTG8zSDNaNk84WDNWcWNKU2xBdE0?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島が後半3発で逆転、6試合ぶり白星！ 鹿島はミス響き連敗…5戦未勝利に（サッカーキング） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiY0FVX3lxTFA5T0VpNmhsWGtrZVZXb0NGMnVkNkozNHNFYzR2ZlpXVDBiNjI5dmhLNWc2VFV2NW95VEtxTFV5MlJQRFhIemFwazZSY3RWV0FaN0xrdDNCZUszRTFRMnpDMkZ0RQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島、後半に３得点 Ｊリーグ・広島３―１鹿島：時事ドットコム - 時事ドットコム</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiVEFVX3lxTE5xamgxWEZmZ3ljc2tHY2prUC1lQ29FQkowcVVMLXlWeGJxT0taVEJxU1ZFa2N0c3RHVXIxVzQ4UVhDZ0VkVmFwNTZNMU1fRFBkeUw2Mw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">首位Ｆ東京が快勝＝広島は６試合ぶり勝利―Ｊ１ - 時事通信ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMicEFVX3lxTE9tWkNQU0JkTGxNMDRVdHRYNEpZQWtJN2FJNEgwb3lIOU5lWFVCZ0JaX1NnT0JUU1ZQdWJ5M08xMlJ4WUw4Y29iLUFKaThQN09kM2NtQUdNZnpmV1NqVlFFcjRvOW04cWVOUXExZ3RrSGzSAXhBVV95cUxPUUNQOEdmVFdqMWdjSDRhUUFnUFBHOGhqOG0tM2k4QWQyUHlXQzRmemxwdFhESjhNWlExc3hWUG1JYU5YSzlIUExOb0ZMeWdXN0c1NUttZVRCR0gtUWc0RVFxUVBydGlVVFlITkoycE4yNTRZbE9haU0?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】東浜巨が亜大の野球教室に参加　子どもたちから刺激受け、後輩からは助言もらう - 日刊スポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5XeVdYRUhKQWZMOE9GODFkVlcyU0t3WFNBYmdDLVNlR2gtWUdxbWlFSkVINy1aOXJfcS1OYkZ1NkU3NzJMdTc3ZkFwa0hMSDM5bnJvWDRSeVAzR2VHcXVoV3pTOUFEbkxGRnF1bkV0dHY5X2Zld1lyc3VoNWd3ZEE?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・東浜 亜大後輩で前広島のオリックス・九里から“カープのトリセツ”入手 １月合同自主トレ参加へ「皆さんとお会いできたら」 - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606011?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">米国産ジャガイモ病害 別型が発生</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606051?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「退職給付金」ビジネス 問題点は</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606101?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">香港ファンド 永守重信氏らを提訴</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606061?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">全日空 会員サービスを一時停止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606058?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">クレカ低手数料プラン 店側の訴え</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606084?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">俵さん SNSで素敵なことシェアを</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606014?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">情報教育の拡充 人材不足など課題</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606006?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">闘病の子ら メタバースで修学旅行</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606001?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">若者8割生成AI利用「大事な存在」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605861?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">路上プロポーズ映り 世界から祝福</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606071?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">九州南部や沖縄など 竜巻に注意</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606045?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">再処理工場 完成約2年延期で調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606060?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">新潜水艦に極超音速弾を配備 調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605950?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市内閣の若者支持急落 JNN調査</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606050?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">EV欧州市場 日EU協議開始合意へ</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 18:20</p>
