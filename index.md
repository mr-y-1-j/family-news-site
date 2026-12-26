# 🏡 Family Portal 12/26

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: くもり</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(220.0 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(120 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">7じ 20ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE1YUmlQVFNlYUNuQURrWjFFSVBTWHM5S0VIRlREME9MS1FhVUJJN3dYVjY5T2FORDBhRV9aQll2aGNYYnB0WDZHd1VmQkhveS0zaWtIeGsxeThIT3lkVGFwTnhXSXVIRmpld25Hdkc0WWxRc084S01aaVJfTWlLcVE?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・松田元オーナー「反省しかない」 ゾンビたばこ騒動＆成績低迷をファンに謝罪、新井監督にはハッパ（スポニチアネックス） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMikwFBVV95cUxQR3BYd3QtMWo5WTR1UUhka3lBSm1GeWFsODZMUVluTDlKc1UtRE1Kc1N1amtqSUJzcHpPN1VPQW5SbW0zS0swbHd2MzY5M21iNVRtRVVPaWVSWEJTWmNvMXphd1E0VWltYzl6Y0VZNmxPMDUtcHFsT0lESkZvc3VpYmM2OWdobEtjSTNhQ0NyVFliSkU?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・松田オーナー「反省しかない」とわびる 5季目の新井監督に期待「厳しく、明るく頑張ってほしい」 - サンスポ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiXkFVX3lxTE9Wc0JOaFJtclR1bTcxdGkyeDhhUDJMZXJRV1ZpTFdyY18ySzVQVFY0TS1EMUJPd1J0S1pzckxfR0dkazk0Q2o1aUM1YUJkaFBCb21qSTF3T3hxeWwybGc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・松田オーナー「反省しかない」 新井監督に託す来季 (2026年12月25日掲載) - ライブドアニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFAxR1V0bjNLaEJtc1RIQzVxRzlNMjE1T3RwVlpEWHZ0d1JFQWhfUHU4ajJMMFZ1c1lYdFhqNUQyaWNEbXRET0ZiNlJpaVdPTDlodmlsbkY2WFFmZw?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島の新アリーナ、380億円の資金集めに高いハードル 企業の「寄付90億」難航か - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE9RdVgyQjIxY3VONmUzMXJYNmNoSTZfR2pXcFdrRmR4anZkMmdZa1pnTG5VQUQxUm1rZ25BUXU0UFVCRW9lZU5mdFl4T1FiV1Bjb0RQQXhrVGs4OWxDMjR3Ni1PYVFLbWd0VjdWeXZMNVFCWEFBTEhSZGVleVlYR2M?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島駅北口・新アリーナ総事業費は最大380億円 会社を設立する計画も - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607647?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">京成押上線 一部区間で運転再開</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607612?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ホンダ 日産に少額出資を検討</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607579?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">大手冬ボーナス 平均104万9千円</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607638?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">東海汽船に再び行政処分 運輸局</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607608?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">バルミューダ 北米での販売休止へ</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607582?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナンバー 約9千人分漏えいか</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607560?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナポータル 30万人分漏えいか</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607576?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">セカスト通販漏えい クレカ全桁も</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607557?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">経産省がサカナAIに最大220億円</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607504?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">メタのAI眼鏡 オランダで販売禁止</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607641?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">マイナ漏えいか 利用者「怖い」</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607626?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">通常国会 1月21日召集で調整</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607628?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">日本海側は広く雪 交通障害に警戒</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607615?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">後発地震注意情報 呼びかけ終了</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6607645?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">訓練の異常性 防衛相に伝達せず</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 10:54</p>
