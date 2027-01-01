# 🏡 Family Portal 01/01

<div style="display: flex; gap: 10px; font-weight: bold; background: #f0f0f0; padding: 10px; border-radius: 5px;">
  <span>⛅ 広島: 雪</span>
  <span>📈 日経: 61,060円 | USD: 162.75円</span>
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
      
      <line x1="50" y1="50" x2="50" y2="25" stroke="#e74c3c" stroke-width="4" stroke-linecap="round" transform="rotate(17.5 50 50)" />
      <line x1="50" y1="50" x2="50" y2="15" stroke="#2c3e50" stroke-width="2" stroke-linecap="round" transform="rotate(210 50 50)" />
      <circle cx="50" cy="50" r="3" fill="#333" />
    </svg>
    
      <br><br>
      <details>
        <summary style="cursor: pointer; background: #1abc9c; color: white; padding: 8px 15px; border-radius: 20px; display: inline-block;">こたえをみる</summary>
        <p style="font-size: 24px; font-weight: bold; color: #2c3e50; margin-top: 10px;">12じ 35ふん</p>
      </details>
    </div>
    </div>
  <div></div>
</div>

<br>

## 📰 詳しく見る
<details><summary>🍁 広島のニュース</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTFB2ZndZS2VrUmo3SURFZEpYY25Zc3hReHVkUWJ3bHJEbmxibTFzaThqRmR3REVpRzdJbTZiQWFwYjNlZzRLNWRxT0VLMnBITUd2YkpJQ09xTHdsQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島広域公園に11億円で大型遊具やドッグラン、広島市が2029年春に - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE5ibUlhU2FpZ0g1T3J2SWtIZkxISjZPbFMzYXNIWWR1QXFaSllpQVdqbFpsX3lqanhUbnppbGFEWjZTVW9kOVdLci0tTTFnUzBVVzVIQnFTSHZhQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島県議選に元国会議員続々名乗り、3人立候補は異例 現職に警戒感広がる - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMiWkFVX3lxTE5vdUItdEtscEpOMmZfay15MFFIYnhqNzR4TWlDZDl3bGx3WUFxU3d2ZVBfbDJyNnBnc18yeFF6cUxQZjA2b1BaQlkxUW9OSEZZQjV2aTBLaGlCQQ?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">「花が輪になる 輪が花になる」 50回迎える広島のフラワーフェスティバル テーマ曲「花ぐるま」を当時、フラワー歌手として初披露した歌手の芹洋子さん出演へ - 中国新聞デジタル</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMibkFVX3lxTFA3c2lzbTE3allITEZ3OUFwM2FWQnJReFR1RXo3VUFpb21sSzRkM3VXQ1lZLU1NQlpnYkhHRlZnbVE5Vl9WNUdxMU03R09nYy1XNmthZFVOcGp1NXlfOEZrbXFXRGVlcGNMVy12a2tn?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島23歳FW鈴木章斗、幸せショットとともに結婚報告「妻とは高校生の時に出会い…」 - ゲキサカ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.google.com/rss/articles/CBMif0FVX3lxTE5rTmxDQ29JcHRGTVJzemRVSXFQbVZhTEpkOG9BLVhLTk1NMFpIQVh2SXhtdkdQZEJjTWhVbXZQbHpXR0xEUndPb3UzZmNrbWREQUFpUndaNFNhaHVkVTVHTkwwd2txZFlRWWhZYXdHNnEwWWJvekhFNkNGTkhXaXc?oc=5" target="_blank" style="text-decoration: none; color: #0366d6;">広島のエースFW鈴木章斗が結婚を報告…「これからも2人で、末長く幸せな家庭を作っていきます」（サッカーキング） - Yahoo!ニュース</a></li>
</ul>
</details>
<details><summary>💰 経済・ビジネス</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608376?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">元日大雪予報 鉄道フライト情報</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608418?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">年賀状の元日配達 3億通下回る</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608413?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">こどもNISAスタート 年間60万円</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608406?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">郵便料金値上げ方針 はがき120円</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608291?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">中国車を2042年まで販売禁止 米国</a></li>
</ul>
</details>
<details><summary>💻 テクノロジー</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608272?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">細断した文書をAIが復元 対策は</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608240?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">GMO攻撃 北朝鮮系の痕跡を確認</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608226?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">メタAI責任者が謝罪 侮蔑的な言葉</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608170?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">ファンがAIで作る原作の続き 波紋</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608141?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">「Gemini」2モデルのコード流出</a></li>
</ul>
</details>
<details><summary>🚨 国内・社会</summary><ul style="list-style-type: none; padding: 0;">
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608399?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">三が日 北海道～北陸で大雪の恐れ</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608423?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">能登地震3年 あなたの感じたこと</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608400?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">逮捕の陸自OB 50人をグループ化</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608397?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">天皇陛下 希望を持って歩める年に</a></li>
<li style="margin-bottom: 8px; border-bottom: 1px dashed #ddd; padding-bottom: 4px;">📰 <a href="https://news.yahoo.co.jp/pickup/6608389?source=rss" target="_blank" style="text-decoration: none; color: #0366d6;">首相が年頭所感 不安を希望に変え</a></li>
</ul>
</details>

---
<p style="text-align: right; color: #888; font-size: 0.8em;">Updated: 11:18</p>
