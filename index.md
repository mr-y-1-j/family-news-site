# 🏡 Family Portal 12/25

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雨</span>
  <span>📈 日経: 60,471円 | USD: 161.87円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(260.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(240 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">8じ 40ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1wTjJKakVCWWE2ckJLNmxLNUxqYmhlalhNb2UyX1VCdC12VnRfMmV4V0FaTTVIX1l2cFNhLVk2elh2eFlLdWtXVjBkRGFTZE9sNU5zYkxCQWxDTkdtTmxjbTA5ZTZUYkN3Ni01UUlvNFBEMG82dk11X0RJUFpQbmc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島退団→社会人名門のコーチ就任へ 甲子園優勝から18年…磯村氏が地元へ“帰還”（Full-Count） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiTkFVX3lxTE1BZ1VSNmVoRUZnSm15eVFKdWlYX1BieHBsUGlqcmVGZnR0b0hfd2IyTF9oN2hJNURIMF9Sek9DbkFjb0tnVjFuNm5mNWlCQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島駅前は2028年度末完成目指し工事進む まだまだ変わる景色 広電駅前大橋ルートは工事完了 【広島発】 - FNNプライムオンライン</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiV0FVX3lxTFBSQ2lKTzJZNnlkVExWQUZVUUU5eXhkNEJFb2E4TXM4ZzRta3d3angxOG9kNTRGdkVkbDFFY2FzM1o2UEJhU0R3TU5lYk1vN3BjbmtYTmp1NA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「本土防衛と中国抑止」注力 - 広島経済新聞</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE85bkZCQ0NMRXFyMjk4MXlPQlRTTmN4djZpaVJQd0FCcVVoaWlJRllUNG9ONnFFNHNCMDgxb0RzaHQ3dEVFQ0YzVnVNRnlHYWFMX2hTdlVpSU85MzJTR2htM0tJSmtRYldLN0NLX0xhOWFRTkZBUTlHMHJfc19lb28?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島など中国地方の山間部や山陰で大雪見込み 強い寒気流入（中国新聞デジタル） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiV0FVX3lxTE1Ja3NQS3lLeEw3dEF5Uy0yLUJUdHJkdHZSRkh4UllFNUJrVkFZRkhTQ2NUVWFKQ0JSNkltWU5rVTZDc3RoeUFSVHZsQkhid2htZlBIZkxuTQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【中四国 今後の雪】広島・岡山・山口・島根・鳥取・香川・愛媛・徳島・高知 29日（火）にかけて3時間ごとの雪と雨のシミュレーション - TBS NEWS DIG</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607494?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">電通過労自殺11年 問題の風化懸念</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607478?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">京成押上線 25日か26日再開目指す</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607522?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ファストリ初任給40万円 27年入社</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607455?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ホンダ 日産に資本提携含め打診</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607500?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">建設労働者の「退職金」転売横行</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607504?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">メタのAI眼鏡 オランダで販売禁止</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607485?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「Qilin」ハッカー逮捕の舞台裏</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607477?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">GMO 停止のFX関連サービス終了</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607472?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">米IT2社 無許可天気予報を是正</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607459?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">NTTドコモ障害 総務省が厳重注意</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607529?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">一般会計歳出151.6兆円 閣議決定</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607531?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">防衛費急増 過去最大13兆円超</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607501?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">広く雨や雪 寒いクリスマスに</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607503?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">米軍司令部 厚木基地に移転で調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607497?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">きょうから日本版DBS 当面書類で</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 10:58</p>
