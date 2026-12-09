# 🏡 Family Portal 12/09

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 59,338円 | USD: 161.10円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(65.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(60 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">2じ 10ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9IVmhMZDZFX0xBR1VoU19BN2RWXzNoeVhIX1pucWFNNFItcVVUZ3BjbXl0cHJBUlVyV21YQ2V2UWQyRTVTOHlRdVJKamJISmFuNlR1ZHVfcWFhRkQtNks1eE9mRll6RnNFVTVtZnFlNlNqbm1aVWlybks5VEY5SDA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島市の歯科医院で発砲、2人死亡 1人が院長撃ち自殺か 「撃たれた」と通報・県警（時事通信） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMidkFVX3lxTE16cFFkUEdweHlybzRlVlJWeXJUcDRYb0lZRXhVLTdIWi1FR0o1Wl92dWZvS0Z0LUMtdVNrTXhFWmZWeU5jUVRlbndBNVpOZy10c0JqS3QzRklUajFuYmVHTFhrUTNUakRxNlBURVFvVGJyQ2pnVXc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「拳銃で撃たれた」…歯科医院で発砲か、男性2人死亡 拳銃のような物を押収 広島 - 産経ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiX0FVX3lxTE42eGh6R0ZaZ21qR1Z1SHNtRVBlVVRWUy1aTlkxeGdiNjZCMEIyWjlicVVRSGxKcklRRHFsNXRnTHdLMWFHU0kwcUo0cHg5cUEzdXZOS0dDZ1JQTkVCRFRv?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島 安佐南区 歯科医院で「拳銃で撃たれた」と通報 2人死亡 - NHKニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMicEFVX3lxTFA3VW96djhZOG1GWGxnM1NDaldGS1pEWXRrWHZ6NEFWMkJBNWVfazE1VkY0WUZBelFtYnFZX0Zic3NYS29ySnVDMnRkZEN0enRELUJOWUR4VTZQRXdUbFlsWlBRc3EtSFJ4TEYxb295c2rSAXhBVV95cUxNcUZ6dEFpNFNKR1d1TFFuNmp4bjRFVGw5TkduSjBYUDEyWXIxbmtjZjIxUmM5a3lRWkctSnhCYlFZWVhUdXc1SnVpeXA3bmRkbXZHZTlEbkFTb3A0ZEM4ZEgwVnJscU9ocmxnSnJSaHIxWGpLc0djeDM?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【現役ドラフト】広島の指名対象選手一覧　９日開催 - 日刊スポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTFBDWDdHV25IdlpaeGhsVGVSb29vZFpIVG1qVGNYNTRaaTJ0UUxyRWQ3eEFNaGpuckNkbDhPWTJteXY4NlNxQkZOal85Smh6R1JLTlBDUWtqLTJwT3Roc1hrOTR0VElXdkxYUVNobkE4MzY2YV93aWNxNWs0ZUZRa3M?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【現役ドラフト】広島は辰見鴻之介、鈴木健矢ら 過去の獲得＆放出一覧（日刊スポーツ） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605591?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">羽田など複数空港でシステム障害</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605570?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">浜岡原発データ不正「最も深刻」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605584?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">三井住友信託銀 5年ルール廃止へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605524?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">しゃぶ葉 カニ食べ放題を巡り謝罪</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605555?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">江東区に巨大DC計画 住民ら不安</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605564?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Google 画像生成AIの新モデル発表</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605537?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">5秒で声盗まれ悪用 音声詐欺脅威</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605571?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">テレビ専用インスタ 日本でも提供</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605526?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">PASMO Androidへの移行機能停止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605517?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">新潟県の婚活システム 情報漏えい</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605579?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">皇室典範 元宮内庁研究職の見解</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605543?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">消費減税 与党「逆転可決」の構え</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605521?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">関文科相側 寄付金巡り記載不一致</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605539?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「65歳から高齢者」見直し提起へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6605541?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">都税収5千億円程度を地方に配分案</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 15:15</p>
