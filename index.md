# 🏡 Family Portal 12/16

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
  <span>📈 日経: 58,033円 | USD: 162.09円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(322.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(270 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">10じ 45ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE5XVHlJZ1BfenROMnZhSEhXRFAwaVpoRDRDWERhMjA1MzdZTmdaNWphTkE5dDFDbHdJeGRZN21FYnliSm1yTG5pQVltVlVyMUFTUFpONW1aZEFhdw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">シャレオ西通りにアニメ・漫画使った新エリア検討 広島市の三セク2社 運営会社トップに伊藤忠元社員を起用へ - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiX0FVX3lxTE5USElScXFmZTJTRkJVeUdabjJ4amJGd0ZQejd2R1lPdTFtUDFxdks4a0hPREVDdWx0Q3lzWGZESFlXRVZLQjZGQndSSElHdXFvUXFLMFN3RVVMWG14el80?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島の養殖かき 県中部で出荷量8～9割減 県「事態は深刻」 - NHKニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9iUloySEFoaDNCT05Qenpfc3N1aG5JODRiQTN0a3pfcTNrQkstNGV4Zi1wS0pwTVJnVW05OG1Ubmc0bkpOMXVUbDlNcGVpb2RidHpKaUJrMXM0bE42SlFvTE5kTEVHa2Y5SjJINWtIdnQ4WEs3am15TE5wclhZVXc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島サンダーズ×ファミマ 3年連続コラボ!店舗ラッピング除幕式に高木啓士郎が登場（RCC中国放送） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE4taEJLeVFLX3lEWG9iVDhvcksxUzJsNFpSVE93bTJwNUpFQ3ZpT0JXNGVJVFItVWxCTDVzeERsYjlJcXA1ZXJoUVVfVFRWRmFvSXFMSVNfeVlCcThxVjAwWTZ1bmtkV1I1VktGcW1XQ2doQmhYWVZfSkRBZHY0ZGM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">シャレオに「アニメ・マンガ」エリア新設を検討 広島（HOME広島ホームテレビ） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiXkFVX3lxTE1qLVY4WG9YTkM1Nlk1ZEJRMDJkajJ3WkR1ektBNVpkQks1Um9pVmppemFNRUVLOE5UTnVnbERHcXFLNG9kekJ2QmQ4MGtnNk9kVU9kZFMwX3ZQQkMyWlE?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">三原則堅持求め広島で集会 被爆地から「声上げ守る」 - 沖縄タイムス社</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606453?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">三菱重に下請法違反で勧告 公取委</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606465?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">韓国訪日客 初の年間1千万人超え</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606469?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日本郵政社長 親子合併案に言及</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606460?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">エーザイ 39年ぶりにトップ交代</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606445?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">中小企業に賃上げ6%の壁 どう対応</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606424?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">EU AIによる解雇禁止へ法案提案</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606468?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">無料でPC配布した「電脳村」の今</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606380?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ChatGPTにPC操作代行で新機能</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606344?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">コーセー 顧客3千人の顔写真流出</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606281?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ハッカー協力者拘束 日本警察貢献</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606472?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">アスベスト労災認定 年千人超続く</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606446?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">EV車の重さに応じ税負担増 方針</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606438?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">3尉死亡 防衛相の責任問題が浮上</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606419?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛省の報告巡り首相「反省を」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606441?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">別の「私的訓練」の様子 密着取材</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 18:39</p>
