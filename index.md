# 🏡 Family Portal 12/27

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雪</span>
  <span>📈 日経: 60,245円 | USD: 161.80円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(67.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(90 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">2じ 15ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFB4UFRveGFGRXBvUDU3LTlWNjJTZ2RoUUNLeEdlekhaTDlIcUFFUDZicmxWaWZyMDEwdGRvdmtxR2dKdzlFSl84NG9IWUNWYTJOMTNSVHlxdEZ2UQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島銀行の行員、顧客の預金着服で懲戒解雇 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiX0FVX3lxTE1mVWhIeHV4dDFTRUZEdGxyV2ZkcU50NDZpYUowOVgyM0xPaXJlQkx0ZTVRM2tfNjRIMlAtei15NDZOVU1rS29raV80TjE3UHFSU2F3OTZpVkJUaWFFQ0Nr?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島 宝飾品店で300万円余試着し盗んだか 大学生逮捕 - NHKニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiiAFBVV95cUxOS0tRX01WR09LVk53YlBDZ3FiU3VaLUZVelY3ZGxBLUZxc25lWko0cVRBcnU1MjdnY25HLWY3YUZ3bHpOWHRDbjl5bi1FRk9FV0pDbXYyUkpXY1RxYmpvV1ZDTGw0WlpwOTNTVVZQZ0hnb00xbzJKN05fV0ktQ0tQVVB5aUpoUVFm?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">元広島カープ・安部友裕が「国産高級車」を納車！ 「乗り心地とんでもねー」と大絶賛した新たな“愛車”とは - carview!</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5oSHJhbXViS21FM2xtdTEydDlTUXpma1UtUGhDeGh6LV9XajZtUmdwTm00bloyWWtlX0ZMeWlNOFBXVy1qMGRhdjJ3Q05NVHdYOEJzdXRlc1ZZQVcxY09wWjFNOTYydHZMWHAzYWtvbHFmdmtKUXBTbVM5QXFlNTg?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】「テディベアオブザイヤー」 會澤翼、柳田悠岐とのトークショーでの装いに「蝶ネクタイとか可愛い代表すぎる」 - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1LWExhcDZ2MHduZVBfbUVzTHppZkJiaWtMWWhySFlLdGFOUjhOMFdMWkNEY2xDa2M5a05iZ0lnYzFVVEZ1RHpwNW1jZG9VcHVkVmUzN1VhZlI4VnJYQkZSZ0ItekdiQWpfMU93T0c0Y3Bpb25UT2lrWkZhZVk1MTQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島駅北口の新アリーナ建設 事業費は最大３８０億円 県内への経済波及効果は 約７９２５億円に（テレビ新広島） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607721?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">麻生グループ企業姿勢 厳しい視線</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607675?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">金利上昇 住み替え巡る相談急増か</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607756?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">地方競馬 外国人厩務員が急増</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607656?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">鬼滅コラボ 丸亀従業員が不正行為</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607745?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">急拡大するコメ兵 売上高5年で4倍</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607582?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナンバー 約9千人分漏えいか</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607560?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナポータル 30万人分漏えいか</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607576?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">セカスト通販漏えい クレカ全桁も</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607707?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Anthropic広報が明かす AI実践術</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607685?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AIでは満たされぬ何か くれる場所</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607746?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日本海側中心に雪 車立ち往生警戒</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607741?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">出生率の目標値 13県が取り下げ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607754?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">特別防衛監察 協力ためらう自衛官</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607672?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛相会見 フリー記者同士が応酬</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607748?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">総裁選で高市氏支持 維新代表明言</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 10:04</p>
