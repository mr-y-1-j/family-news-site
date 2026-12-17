# 🏡 Family Portal 12/17

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 59,221円 | USD: 162.09円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(302.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(30 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">10じ 5ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE9BQ29xVWJHU05CVzJpd0lWNUtQdHlLTWNqZENLekFMZGk4SU40Z0xIblRfcE15U2w3UlE0ZUlta201eVBQU2EzVk5IYUxEMEZFLW1kRU94d1F1Zw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島のアストラムライン、女性・子ども優先車両を試行へ 6両のうち1両 2027年2月 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiUEFVX3lxTE1BVWxiem81N2k2bjU3bFp2b2h4OFdyeDJqdUstdFY0bkRDbGFNSkstajRfYmZraDdHdVktSExBTVQzR01LOGR1OXFSNTdzbnli?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">2027年度 新入団選手発表！ - 広島東洋カープ公式サイト</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE95cjFUc2gwSkN0QXQ2dEZsTmdRZHNPUXNaM2ZBd0ZQUW4wSklkWGtyNVJYU205cXhKdUVpSEdEaV9Wb1RRRWMwaHhnc0tyNmJpOGNqU1NmMU9UUV9MVHdvdEtMaER4UDY3akJVUnZhTGt2VVdIbXBQV0xPNkFONjA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">年末に向け繁華街・流川で防犯パトロール ボランティアを横田知事が激励 県警も警戒強化 広島（テレビ新広島） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTFBXYnVzNFRjNkdUTFBBTHNlUlJCcng5QmVndUVhd2ZVdndrb2IxSV80Qnl6RnVraW1xZkVIZkR1cWVsRVhLUGl2WWVNTzA0YXZtSXFZYThIWW01M20xd3h4SWlTSlR5ODJqVGNRWXdhSl9ndFFrTllBbUZiNTlrUTg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">中高生ら対象に留学フォーラム 体験発表や相談 19日に広島市南区（朝日新聞） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE00T0ZxY2hwa0VScXB5ZkNtRjdNN2FlbWNtYTZ1ZzY4Sm8yd2pPd09SZEhtYTJUYkQtVWlzWlliTzBjYUFYeXVwdWZiVGI2UHlfQjNudjZ4d1ZMZE5OaFlIR3ktZWZzTmlJTmR2RndTd2F4TlZ5RHRmUmlSNUV4eUk?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">安全保障関連3文書の改定めぐり、原爆ドーム前で「非核三原則の法制化」訴え 市民団体など約130人が集会（テレビ新広島） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606490?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">情報漏えい パーク24に行政指導</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606465?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">韓国訪日客 初の年間1千万人超え</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606460?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">エーザイ 39年ぶりにトップ交代</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606461?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">アシアナ航空 38年の歴史に幕</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606477?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">勤務時間外の連絡制限 実現する?</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606511?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">米4州司法長官ら 米中AI大手提訴</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606424?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">EU AIによる解雇禁止へ法案提案</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606494?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI同士が雑談するサイト 注目</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606468?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">無料でPC配布した「電脳村」の今</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606380?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ChatGPTにPC操作代行で新機能</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606519?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">自衛官ら逮捕 傷害致死容疑も視野</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606509?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">私的訓練 陸自隊員ら5人を逮捕</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606496?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">私的訓練 口外で数百万円要求か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606501?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">私的訓練 報道後も内部説明一貫か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606485?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">首相と習氏対話「台湾」発言後初</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 10:57</p>
