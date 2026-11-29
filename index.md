# 🏡 Family Portal 11/29

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 58,711円 | USD: 159.51円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(12.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(150 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">12じ 25ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTFBUZXBrR0pnMFhwbVh4TWN6aTBpMHlVdjRzU0hIWnFXMzVnbWt3akFWRnBzemlZOUluclk5eTZNZEJyZWRqODhkLUxLV2w4Z0xqWUR4VlVOVUJvNnB5NVdBcVVRRjExTk05SFM2TWpicW1wMFNzd1BHaXZMWlhEYVk?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島からＦＡ行使の森下暢仁がソフトバンク入り決断 生まれ故郷の九州が新天地 ４年総額２０億円の大型契約（スポーツ報知） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9KOUYtMDBINWF3UFBNakhqbG9zOFlMZHY0aWh2VW9ydUQyTXhQTm56Wl9waWxubmF2dnF0Zld5MklJVmhab2QyT3NCcjdWMU0xZUtSRmlVVjVMVHQ4clJrSzgyYm5YZFhiVzNzTGRURDlkVlg3Qzc5NUxfX29DSGs?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">FA権行使の広島・森下暢仁をソフトバンクが獲得へ 4年総額20億円超の大型条件で巨人などとの争奪戦制す - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5PcTlQOHZLQjFIQTlWeFNvRHdZUnNZb1g0ZVhQZmxCTmFsVUt3VWFMSkVmVzdHV1N5Rk1HN19mSjE0MFRDd3VYdWk0VlA3TURhX3ZSS1JwWWh3OVVsamM2Q0Q1YTBUcHRHYmZQXzh3N0lCNktQem5Td1d5TS11Zmc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「予想通りソフトバンクか」「4年20億は残せない」広島FA右腕・森下暢仁のSB入り報道に騒然 他球団ファン戦々恐々「ホークスどこまで強くなるの」（CoCoKARAnext） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeEdSLVQ0eXRvZjVXeGJINEtrTmxvTjRRWWJGOXFYa1dFZnh4N3VGbDhybFd0eTluN285ekRzakl4LU1xcmVRb0QzTUhGSXhKaUh0aDBWNlNQN0gzdnRTSE1xV2RfNUlPQkZqSHQ2eEpYeHJmMkFfU2F1NmROMXMtWjdEd1N5eEZHdmJZ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">柏 vs 広島 : 第17節 をライブ 中継 | DAZN JP - DAZN</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1OR1c2X1dHcDdxNDJaeDZJUjhYZS01WjlrWXdBemFFSTJtaHZjZVU4b2QzVnJMWGo5M0dKNDFnd01TcjgxWFAwSi11ckZvMUVualU3X040TnhtX0lReVJ2bTB2UjVVenhyUmNZb3VzVUxnMS1aVzlIT3NqQzkySmc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">J1最新の暫定順位、柏が広島撃破で2位浮上 首位FC東京と勝ち点3差、清水は8戦ぶり白星で暫定4ランクアップ - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604326?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">銚子のサバ加工ピンチ 6社が倒産</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604379?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">外出に部屋着やパジャマ 潮流に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604377?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マッチョ積極採用 介護業界で挑戦</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604380?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">小2から株式投資 金融教育に関心</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604312?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">書店がYouTube 10分で4千冊完売</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604362?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">自治体ネット安全強化 実証実験へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604317?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">OpenAIがAppleを反訴 AI巡り対立</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604297?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">人間さながらロボ発売へ 中国企業</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604294?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">SNS動画 支持獲得を狙い各党注力</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604215?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナアプリ 旧Ver.に脆弱性</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604378?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">冷たい風 日本海側は広く雪や雨に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604330?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市氏側 昨年企業Gから分散献金</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604325?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛費5年「60兆円弱」米側は難色</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604337?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">金融43社 片山氏団体のパー券購入</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604340?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">政党収入 グッズ販売で数千万円も</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 11:43</p>
