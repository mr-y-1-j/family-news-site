# 🏡 Family Portal 12/04

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 59,945円 | USD: 161.08円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(60.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(0 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">2じ 0ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE02UkxQeGNqcTB3QWNQOTBFekoxb3JTdmxUX1Q4QnhCa0dIUlY1WU1tLTBVMnN6V2tVZGlkZjJDcnVrc01aMjNpanRWdmUtLWxHSERxUGVNaV9EY1A4dlBCeFkwdmZqVUoza09NaVN3VTBiX3VZX2NPcU9Ucjh6X1k?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島県】12/5の天気予報（FNNプライムオンライン（フジテレビ系）） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE9UYThHX2NVLW1NSUhwRE5LV1FOZUs1NTdHY20tdW9JV0t3VWNrVWZyZVg3NFRQTHV6cGRxMG5LT3BvOWMxaVZiU2RULTZvamNpQmNlb3pZSm9VZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">12月4日の市長往来（広島県西部） - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5xSVU0MzRFQmRwM0hXbFNWRXJwd3BsQkc3dlRSRU5BeHg2aTVfYXluZHE0UHVsZEl5WHlMUXk1T1diblo0MHVEXzBlNXVlQ0ZSaml2dXV2V1VDb1Y0ODJnaThhRFhiNExKdjhPOU5ZS00tei1PN2d2clFWU0NIaWM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ロッテ、小園海斗獲得を正式発表「絶対に結果を」 広島には感謝…騒動は謝罪「多くの方々にご心配を」（Full-Count） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiaEFVX3lxTE5rWGdXWVRVSmdpNGZsdzNFdERIekJLMW04bE83ZXo4cGw1LXpVUV9nenFnTHN5V2RHampXd1E3VDJQQTd4MmhySW00MHFsZXV4VlZaM28wdDBPTzNUUGppRmpTc0xLOC1a?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ロッテ、前広島の小園海斗獲得…「ゾンビたばこ」騒動後に調査重ね支障なしと判断 - 読売新聞</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5fMnNyd05FQXFCOVNzMnVPcXVSenQyNldrZEtEWW9MX19Yc3BnRmFLbTd4NlBoVmV5R1BncW9xN2VwV2JKRFN4bVB3RE9nNVBJQXVOUFpUWlA0dmFwVWRySHB2a0JTMUFKYzY5RV80ZEhLN2dOQ1lhU1kyVUJWM0U?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">カープ戦力外の小園海斗が千葉ロッテ入団 「本人が野球を通じて信頼取り戻せるように」ロッテ球団本部長がサポートを約束 - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605053?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券 情報漏れで被害補償検討</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605048?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ルネサスがシャープ亀山第2買収へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604967?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">リニアトンネル掘削完了は25%程度</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605029?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">神戸で全国初「空室税」可決 解説</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605052?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">過熱する「NISAブーム」背景は</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605001?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">SNS「年齢制限」見送り検討 なぜ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604969?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">富岳への不正アクセス 理研が謝罪</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604960?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI玩具 子に贈る前に考えたい点</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604955?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">馬喰町駅事件 AIの画像がSNS拡散</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604900?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">読書記録をSNS投稿 若者に広がる</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605046?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">国民民主党 浅野哲副代表を処分へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605024?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">パーティーに高市氏 文科相認める</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605020?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">中低所得者支援 最大10万円で調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604999?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日米財務相 円安に「高い警戒感」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604989?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">破綻恐れ 私大へ募集停止勧告可に</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 19:51</p>
