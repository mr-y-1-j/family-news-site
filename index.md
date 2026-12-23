# 🏡 Family Portal 12/23

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
  <span>📈 日経: 60,460円 | USD: 161.67円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(49.99999999999999 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(240 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">1じ 40ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiaEFVX3lxTFBWNkgxd1ZrQkNHVi1tQjhhY19XbmFneUNaYXdvbzViYUFLTUJONDdQeG9yMXh6WUszT25jUkNjbS1pc0Z1Y184N0ExWmQ2Vk9wNG53RTZmMEZiRG0tMXBQR3hMdzk3WjRw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">日向坂46 髙橋未来虹さん 広島の備後神楽に出会う - NHK</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1sb1p6TVRTblAyV1VQekM0OUpFVFV0VHdhLUNhRzFFRkprbWw0b3Uxc1c1eHhWYnlPRnVXWGVEUVYyMlZfOTVVRGlOYnJIOWdXUHJacGdEb0xOM0swcHdVUXpKUWhVMkxJQmc5bEUycXRsTHV6UEI1NEtpLVpGTGc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">クリスマスツリーの飾り、よく見ると金色さなぎ 広島のこんちゅう館（朝日新聞） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4NmM1dXFMNG9ZTi0xTmxVdGhWQi05WjF0dHFjdkp4TEtrc2N0RGFsWFo3d3ZYZk9KYktBeUROWVROQVZtdUw3ZmJ4cWhPUQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【西広島バイパス】工事本格化から１年 渋滞３．３キロと当初予測の９キロを大幅に下回る 引き続き「迂回路の利用」を 【広島発】 - FNNプライムオンライン</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE5QeUtXSUM1ejN4Z3VERURIRm9NYjJIM01UT0ZCVVh5M3kxLW92dXM4cG1uYlZNNEFuQ0ZyMnpLdmg1ck9seVN3ZDl4RmhsVm96dHVlMEIyMEZUdw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">水辺のカフェ改修、建築学ぶ大学生が協力 広島市中区の京橋川沿いで工事 - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE0wSm4wMjFWRmN0U0F0R0xQTTRPaFl6bUJzdkNMT1d1cVpKSG1IM2ZEUXc2cnJMaHdlMnVPYWJGVzg4eWZNc3pKX3BtOHhhRjRnNWYwYVhrUjkwTnA0dzBjNllQd0xqTUZQUTFlLVBKWVR4TmZMZG5sSzJTM2FUVXc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">防犯カメラがとらえた事件の一部始終 広島市の宝石店で男がネックレスなど約630万円相当盗み逃走 近くで別の窃盗被害も 警察が関連性を捜査 - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607278?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">京成押上線で脱線事故 けが人複数</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607251?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">岩手の日テレ系フジ系 経営統合へ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607255?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">野村不動産が所得隠し 追徴課税</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607258?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">S&P エヌビディアを1段階格下げ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607229?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ソニーグループの本社ビル 売却へ</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607216?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">全番組ネット配信案 地方局の困惑</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607163?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナポータルに不正アクセス</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607084?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナポータル障害 一部申請停止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607141?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">Claude新モデルに利用制限 批判</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607091?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">三井住友銀 古いiOSのアプリ停止</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607253?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">生活扶助基準額 11.1%引き上げへ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607238?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">関文科相の交代論 政権内で再浮上</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607183?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛相「3通で想像つきますか」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607220?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">隊員死亡 なぜ大臣に重大性届かず</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607266?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">衆院の定数削減法案 熟議に乏しく</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 10:51</p>
