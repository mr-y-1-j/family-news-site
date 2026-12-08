# 🏡 Family Portal 12/08

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 60,012円 | USD: 160.40円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(142.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(270 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">4じ 45ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE45TGk5MVR0aGcxVFRJQllFd3dQS2trRERaa21OUkl6MXpNdjhNd3hVOHJhRWtBTlNWRDVnRlZ4VkpYeDhQMTVtWkdhTk5NUWo1ZHhQeUVha1NnSzdBT0NvbV9ZUHZjaTRXRWtnMVpXNHFZMzIwdmNiZDRvZjVjcmM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】島内颯太郎は2000万円減、自己最少登板に「持ち味の真っすぐを投げられなかった」（日刊スポーツ） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTFBDRE1FdWJWd1Uzb2hFRldvQ2t2LXpSdUdSWHN1N3RUb21nY3JRSkhTbUJ2NVBJVmFMeDNSc1ZoUE1Qb1dfbDZ4MzBaTjBMVnI2ZTdYSEpWMVYwaHFBbjUxeUF4X1VERE9KYzlhcF9rbWJVYms3cDlMc0VMeDBobHc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】島内颯太郎、２０００万円ダウン更改「今年は１軍の戦力になれなかったし、何も言うことはありません」…自己最少１２登板 選手会長としてグラウンド内外で苦悩のシーズン（スポーツ報知） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiXkFVX3lxTE95Uk04SXBDYzY4SGtDRnZScDIzNml1Q3pSTXBNanZTenlmX05rbjdpczdqN0lPS0RYVlhyZnRLMmJuMWdsOVJ3bmE5TnpjblBMV29PcTAxRjA4Tkp0Tnc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・島内投手は２千万円減 「１軍の戦力になれず悔しい」 - 沖縄タイムス社</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMicEFVX3lxTE9HRTRFUlpaV05DdUhPbFpXa3BrZVRKMGRhampSZy1ZMUZ4bkZ3cDhQVlBTNEVtS1dGLU9ORXV6NjFGeU1SZjg1MllHaF9Mb0c2TU0tM2s0MjhWTWRtTkdZejJlX1FhZC1NQU8wU254SXHSAXhBVV95cUxQdW1tVURBS19tSXFvVG9oU2lFZ0hNaUE5TG5xMjZBNno4RUJ5SUZyV2k1NmpMMkFlSkhjNVdXc1RJc0FUSk12N1lIVkdVdDZ0dTVxQkVCWXFkZWdsZ3JYOHlaalJoYVlmbEpmb1VfUEtMaTdrVFpWLWs?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【ソフトバンク】広島からFAの森下暢仁の獲得発表　複数年の大型契約で背番号は「18」 - 日刊スポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE53Qk5qYkJoajBmMUNJRXRwLUM1OHVPSExfODU1TENDSjQtTmt2MHZQMFFodWkyanVBZC1ETzhIODZHRk1OdEEtcnNGR1NWT2hmQUQtMmtzUEd2YzA4VU4wakVxX3pBcHdFSzBHVGxVYXVia2ZGZjBYQ1VDZ0lMMDQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ソフトバンクが広島から国内FAを行使した森下の入団を発表 背番号は7年背負った「18」を継続（スポニチアネックス） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605464?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">オルツ粉飾事件 前社長に実刑判決</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605443?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">10月の実質賃金 10カ月連続プラス</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605475?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">物価高倒産 初の年間1000件突破</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605476?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">パルクローゼット 約960万件流出</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605447?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">個人向け社債発行額 初3兆円超え</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605485?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">KARTE 情報流出2億件超す可能性</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605466?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ミルク作り20秒 ベビーテック進化</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605458?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">家系ラーメンアプリ 毎月赤字の訳</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605398?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">硤合さんの硤 記事でなぜひらがな</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605365?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">子のSNS 一律の年齢制限は見送り</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605445?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">消費減税関連法案 野党と隔たり</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605446?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">長射程弾搭載の潜水艦 建造着手へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605455?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「私的訓練」隊員死亡 防衛相言及</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605479?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">都に税収偏在 隣接3県知事の訴え</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605431?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">分娩基本単価55万円の方針 厚労省</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 16:19</p>
