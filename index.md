# 🏡 Family Portal 12/20

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
  <span>📈 日経: 60,482円 | USD: 161.50円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(277.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(90 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">9じ 15ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE52WmxMVmVvcDVEbk9MWTA3ay1GTGE5a2dmY1c0TWthY1d1SHoyV1ZsMEtIXzRaQ0duWmN1VGVoMndwOTFUM3kzM3Exa2VReU1CNWd0cnBtSnlnZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">全国都道府県対抗駅伝の男女の広島県代表メンバー決まる 男子は岡原仁志や原心傘ら - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE85QVh0SC1kcWJHSUdCQmdYeU1VdDNnSzdZUDRFUkJubzNEVmlfV1RqbEpoZDFYVWtEbzZkTVBlVkkwNHIxc3M0S1lFY09nVC1aemUzaWs2Mkh3X2dWVG5KYTBGbnpTUTliXzd6MjlubFg4dEZTV3Y3SndiUFpIZ3c?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「結婚式の日、母さんより先に泣いたパパ」 血のつながらない父へ、娘が贈るサプライズ 28年前の思い出が残るホテルで 【広島発】（FNNプライムオンライン） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE45YnV6SUprOG5FNzQxVFpzQXhjM0k1WkNGck5IbzdJeFA4ampobnY4TXowOVJGSzJxOVk2WUxFYlR2bGVQMlpoZE9ybEIyTXJ3Mk1qNWJBNW5MNDl1UmFlRHJweTU0YXlEUnVBWW9wVEVtcktCRTkwemhOYjh5Ukk?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">23歳の私は友だち7人と、日本の広島に家を買った。逃避先を作るための費用は約32万円未満だ（海外） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9HNDVEWjltRjFPeU9kb3kwd0ZxUW14VzBJSTdLRjNRUG52UDkza0hacHRudVdvdDZXTTNGZmhsanI1eHBENXl6ZXluRXlEbFhqWFJVZ19oWGpZZlp2UHRadGhTcUhNLWFtNTlKTTVPMlQzYktKOE9HdHlacjhlUEU?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「海苔×チーズ×パイ」の意外な広島土産とは? 年末年始の帰省におすすめ! 店員が“自分用にリピート”するカキの缶詰も - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMijAFBVV95cUxPRmMzSkpZNTNkY0JCOWNVYWZCLUcxeGJNbU92Y2ZKQkZEYU9jUk5GMVBUekxManBXQkNuakJMTmZTNzhsM0dwaHo4N1J5dm41WThTLUhNT0dHelh5Y3M0NGhyZ01UaS1wd2l6TVl6eTB6TEFPZWxsVEtfeVBXeHUzaUo2TTk2NXNYTVdVRA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">名古屋 vs 広島 : 第20節 をライブ 中継 | DAZN JP - DAZN</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606756?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">冷蔵庫部品基準値超 最大2230万台</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606782?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">住宅ローン 識者「冷静な判断を」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606851?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">利上げ決定 住宅購入者「想定外」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606867?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「人生100年時代」働く60代の不安</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606749?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">カバヤ食品 全商品の出荷停止</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606856?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AI利用料が増大 企業の悩みの種に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606810?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">シュレッダー細断文をAI復元 話題</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606758?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ファミマ 印刷情報36万件漏えいか</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606664?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">メタ「Muse」企業版投入へ 報道</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606623?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">EUがTikTokに巨額制裁金3300億円</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606888?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">関東 21日朝にかけて積雪の可能性</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606887?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">陸尉死亡3日後 全身あざを省把握</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606873?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">地震続発の恐れ 調査委「注意を」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606868?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">私的訓練 陸自で死亡通知出されず</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606877?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">27年度の防衛省予算案 全容が判明</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 09:14</p>
