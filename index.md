# 🏡 Family Portal 12/14

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
  <span>📈 日経: 58,684円 | USD: 161.88円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(357.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(330 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">11じ 55ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE9GTzdleVloSVQ0d21kTnAzM3llZXREWk5jQlFZLU1QWTdTanhLT0V4WkVXUXFkdTgzcmR2enpMVE5XUWRVRVBYczB4MHJJTV9sV3BUZm5POFlDUQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【火事】広島県北広島で民家全焼＜動画あり＞ - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5SMjRUMVBlakFXYUlDT3VhZndIUnNCS09obTN1dkx5ckoyMXRzTXR5c1FvVm95MmlBY1NROWNZV3dDTDZ4eThTc0JFaGptOVlmMEU2QVZRV1N1NjZSQnR1ZFNWZEpCTEU?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【雨の日多い】広島市中区 既に12月1か月分の平年雨量の２倍以上の雨 今週もさらに増える見込み（広島天気） - TBS NEWS DIG</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE0zdF9PclZPMFpNU3lrRWRySzhwTlFxYlREd0IzY3dwRGZBSDg2T1BQS2thTU5yZVdQMER5MjUyU1pIZW5ZSktEYzhLVFFGenYtN1h5RGVaRlZmZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">カープ広瀬純コーチが一日署長 広島市南区で詐欺被害防止呼びかけ - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9Gb2pHeHBFa2plVlROY05CWE5OWG5BTktzZ2owMjRxM2lZNW9ReTJYT0tEcVBFYXdpTTNKYk5XNFZRQzZTZlpyUGtxb2ZPbWxlTkRWMHlEcHEyOTA1Y0JUMHAwVks2WHlwVjV6RWlkNlduLTZHYVFnc0hLakpReDg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】太田光は４年総額４・８億円の大型契約 球団初のＦＡ戦士 ４年契約は「宣言残留」の床田寛樹らと並ぶ球団日本人で最長タイ 背番号は２／入団会見（スポーツ報知） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMibkFVX3lxTE9MM2ZjLXlHbXVwQVBlQTV0V0paVTY5MkRKSXJSaTloQW9veXh0UG9nVzFFZzEwT0VJR3d6aFVPNkMtalNSdDNVcXRqTGdJVWRJVHVhMjIzU3NUVTRBQTJoM2RjNmFSd21LMS15dVhB?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島 FA移籍の太田光が明かした熱き思い「外から入ってくるやつが何言ってんだってなるかもしれないですけど」「僕がイメージしているカープは全試合満員」 - au Webポータル</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606208?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">楽天証券漏えい 2月にも集団提訴</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606212?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">帰国のアステラス社員 心から安堵</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606235?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">成田空港会社「土地収用」を申請</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606231?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日産 新型スカイラインを先行公開</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606217?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">賃金伸びない日本 労使交渉の現状</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606218?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ヨドバシ 顧客メアド1043万件流出</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606176?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Microsoft Azure障害 日本も影響</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606158?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">新INFOBAR 誰が予約している?</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606105?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Agoda CCOが語る生成AIの戦略</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606084?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">俵さん SNSで素敵なことシェアを</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606225?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">特別防衛監察を実施へ 防衛相表明</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606197?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">消費減税法案 参院で可決・成立</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606207?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">常陸宮さまが入院 脳梗塞と診断</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606230?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">バックカントリーで遭難 どう防ぐ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606196?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">今年の漢字は「嵐」</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 18:44</p>
