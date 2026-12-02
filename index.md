# 🏡 Family Portal 12/03

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 晴れ</span>
  <span>📈 日経: 60,633円 | USD: 160.96円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(202.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(270 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">6じ 45ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5VdFk2SHp3QWdyZ1ltcTJUSUNKTTNXQ01sUW9MMTlMMXNweWlWNVJfbXZiSVdDcnY3SXVMNk5zdTRueU5hcE1nYlVHMEtWd1R5QjgzcTlZUFRRYUVHY1VQWS0zVlZBM1RQS3c3bGV4Z0NDNS16Slk1Yk5td0FFZWc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【広島】菊池涼介「最高の評価をしていただいた」現状維持の１億７０００万円プラス出来高で更改 来季が１６年目の３６歳「使ってもらうために準備するのが現役」（スポーツ報知） - Yahoo!ニュース</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiX0FVX3lxTE00MEFTMzJMaU5sQzJpaHRta2pqVE1MdDVXLTBySDJfV1dfNVdGRnJzRzMtcllkTkRDS1V3SDFiVTI0STJ0aWpaWE50M094TVhJVk9PZjUxa3JobU41WHhF?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">景色が一変 昨オフ広島戦力外右腕、独立の徳島経て、日本一のソフトバンクで350万円アップ更改 - 西スポWEB OTTO!</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMic0FVX3lxTE14d1hpMTJHMFhEWDE0T3VMd2dDTVN2VXAxMzNtQmZFLW1iS3BDSERmNDgyNGczem9EMHZIVkt0WUxONlNXRHVON2paWmVwZ0VoTzY3M3RndVhTb2UtUzJNbTdVQ05ZUExtU1l4RzJwYTc3aHc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島・菊池がＦＡ組の移籍に本音「痛いです」 若手の台頭にも期待「プラスアルファになることもある」 現状維持の１億７０００万円＋出来高でサイン - デイリースポーツ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFBrRDQ1Tkk2Q1kzY0w2SWE1UzhabHNhUWQ1OTJJMGtHVF9ibjJhbEV0X292cnJWbENRc2xTMzg2OTJJd3JCMnpES3R3eFd6NjJOX1I2ZTVOVnBDQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">【続報】「薬品がかかった」東広島のマイクロン敷地でやけど、従業員2人搬送 気分不良の9人も - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE55RWhkakZKNGhLcjRlaUpITFpyZWF1RUpudUUxVjFjelF6bk9jMHNfSGFxN2tGaVZIOXAta0hOaUpjR2JuRFdBWVI0TE5mRW5HRDl6QTR3Nm8xaTlONmxSa2NhbHd4Nk1CZTBmYkpWcXRBUG5CTU1DZkFuQTBNdTA?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">マイクロンメモリジャパンの工場 薬品浴び20代男女がケガ 広島県東広島市 - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604825?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">円下落 一時1ドル161円台前半に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604747?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「投資の神様」バフェット氏死去</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604780?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">バフェット氏死去 生前巨額の寄付</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604792?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">北朝鮮で物価が60%上昇 韓国銀行</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604836?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ベンツ 7人乗り新型EVを日本投入</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604828?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">京都銀行 1万人超個人情報漏えい</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604709?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">K-POP界に激震 AI歌手の曲が1位</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604615?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">首相のX 著作権者の許可得ず投稿</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604578?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">AIが暗号解読のうわさ 懸念広がる</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604502?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">炒めロボット 中華料理店で広がる</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604831?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">支援金は年27万円超も 財務相示唆</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604848?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市氏 21年の関氏パーティー参加</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604783?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">高市氏 Xに写真「了承得ず」掲載</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604768?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">スマホ記録抽出令状巡り 違法判断</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6604760?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">陸自再編案 10年で定員1万人減</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 02:04</p>
