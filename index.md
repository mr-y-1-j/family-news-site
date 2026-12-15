# 🏡 Family Portal 12/16

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 58,198円 | USD: 161.98円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(72.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(150 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">2じ 25ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE0xQzFPc0lDOFYyTExfcGI1V0Mwc2M2NV9EaFlJd0xJUjJWbGYtZWxZQUl6UGo2NTJibFJYYUtqbm9vY3pueVRfZGFISnRFdGlKTTFqZVlnT2R4a091NC03TmhnZlRaeWpRYXYwdEZBbVVPZ3RIU2FSOEJqNmJzM3c?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島から戦力外…「通訳で残らないか」 31歳右腕が引退決断、忘れがたい「一生の宝」（Full-Count） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiR0FVX3lxTE5Fd2RiZ0plNW5HYnoyYlJwZ2Zkcm1OeFVkazRBSWVzYUZTOVVJOUtKVWt6RVRncXIwaXlnbHk3X2lCUTZrZ3B3?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">ケムナ誠が現役引退を報告 今オフ広島を戦力外「下手くそすぎたのにここまでやれたの奇跡です」感謝の思いつづる - スポーツブル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMikwFBVV95cUxOWFIxZU1LZjQwcVZjdEpOeEtxR1RoV0Y3YnVCUC1aaXEybnA3bVdYMzhLQ1BFMzB5VDh3bW9EbE9jYmhMRUs5VGNoWmZpWFhFMUZ4WlV5TnlfVm93UW1lb0JleE52SWYzTzhUNmhVVFdCNDhIT3pLdXY1QkFIRE1vTHdrV1p6TlJYMFhiTWRzVktILVk?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">元広島・ケムナ誠が引退「野球選手としてのキャリアを終わらせることにしました」 - サンスポ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE9EbGVVMzNXSVN0TE14TjZrbExoQUxHcGUwQjI1S2JyaE1QQm8zOUJPem9Yd3BkOVJnSUpRTXM0TDg0NjRsSm5hRVAzajNmT1RQcVpuTURBZ1g5QQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【事件】広島市南区でシルバーカーの女性がひったくり被害 60代？の男逃走 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5Kd3JfMEJncmo4ZUk4UFhHdWV6WkpOdG9oMFgwdTMwZEd3SF9hQmhGTG05X3hyQ1E3NlFQbTZ4RkRjYmptS1EzWXVyUG13RVp1SElxOHpuSnZUQ2VMWHp4eFhQNTFBZi1kOUlDZGt3eXZXcmtzWmFWc0ZZLTB3SWc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市でひったくり被害 高齢女性シルバーカーに乗せたバッグ 逃走した男の行方警察が追う 南区・旭2丁目（RCC中国放送） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606343?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">免許画像流出 パーク24社長が辞任</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606384?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">就航わずか3年 トキエア経営破綻</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606331?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Bleu Bleuet 会社更生法適用申請</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606326?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">JAL 2歳から座席購入が必要に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606383?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">森永製菓 おっとっとなど値上げへ</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606380?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ChatGPTにPC操作代行で新機能</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606344?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">コーセー 顧客3千人の顔写真流出</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606281?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ハッカー協力者拘束 日本警察貢献</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606270?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">韓国の無料国産AIサービス 詳細</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606268?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">引っ越し手続きの一元化 課題も</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606363?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">蓮池透さん死去 家族会元事務局長</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606352?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">蓮池透さん死去 蓮池薫さんの兄</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606329?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日米中首脳が貿易巡り応酬 G20</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606364?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">維新 非核三原則「堅持」案に反発</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6606376?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">3尉死亡 陸自トップが対応を釈明</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 00:50</p>
