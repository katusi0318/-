# -

<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>作物栽培ガイド - サトイモ</title>
    <style>
        /* 6. 背景色や文字色など、CSSでの装飾 */
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: #f4efe9; /* 温かみのある薄いベージュの背景 */
            color: #333333; /* 読みやすい濃いグレーの文字 */
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: #ffffff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        /* 1. ページの一番上の大見出し */
        h1 {
            color: #5c4033; /* チョコレートブラウン */
            border-bottom: 3px solid #8b5a2b;
            padding-bottom: 10px;
            margin-top: 0;
        }
        h2 {
            color: #8b5a2b;
            margin-top: 30px;
        }
        /* 3. 箇条書き（リスト）の装飾 */
        ul {
            background-color: #f9f6f0;
            padding: 20px 20px 20px 40px;
            border-left: 5px solid #8b5a2b;
            border-radius: 4px;
        }
        li {
            margin-bottom: 10px;
        }
        /* 4. 表（table）の装飾 */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: left;
        }
        th {
            background-color: #8b5a2b;
            color: white;
        }
        tr:nth-child(even) {
            background-color: #f9f6f0;
        }
        /* 5. 画像のスタイル */
        .crop-image {
            max-width: 100%;
            height: auto;
            border-radius: 8px;
            margin-top: 15px;
        }
        /* 7&8. ボタンのスタイル */
        .btn-container {
            margin-top: 30px;
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        .btn {
            display: inline-block;
            padding: 12px 24px;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background-color 0.3s;
        }
        .btn-school {
            background-color: #2e7d32; /* 緑色 */
        }
        .btn-school:hover {
            background-color: #1b5e20;
        }
        .btn-栽培 {
            background-color: #ef6c00; /* オレンジ色 */
        }
        .btn-栽培:hover {
            background-color: #e65100;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>サトイモ（里芋）</h1>

        <section>
            <h2>作物の特徴</h2>
            <p>サトイモは、熱帯アジアが原産とされるタロイモの一種で、日本には縄文時代に伝わったと言われる歴史の古い野菜です。</p>
            <p>水分を非常に好む性質があり、日本の湿潤な気候に適しているため、全国各地で古くから栽培されてきました。</p>
            <p>親芋の周りに子芋や孫芋がたくさん増えることから、古来より「子孫繁栄」の縁起物として正月料理などにも重宝されています。</p>
        </section>

        <section>
            <h2>イメージ画像</h2>
            <img class="crop-image" src="https://images.unsplash.com/photo-1628102476634-11816ef06c01?auto=format&fit=crop&q=80&w=800" alt="サトイモのイメージ">
        </section>

        <section>
            <h2>栽培のポイント</h2>
            <ul>
                <li><strong>十分な水やり：</strong> サトイモは乾燥に非常に弱いため、夏場は特にしっかり水やりを行い、土を乾燥させないようにします。</li>
                <li><strong>定期的な土寄せ：</strong> 芋が大きくなるにつれて地表に露出するのを防ぐため、成長に合わせて2〜3回の土寄せ（土を株元に盛る作業）が必要です。</li>
                <li><strong>肥料切れに注意：</strong> 栽培期間が長いため、元肥だけでなく、土寄せのタイミングに合わせて定期的に追肥を行うことが重要です。</li>
            </ul>
        </section>

        <section>
            <h2>栽培情報まとめ</h2>
            <table>
                <thead>
                    <tr>
                        <th>項目</th>
                        <th>内容</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>種まき（植え付け）時期</td>
                        <td>4月中旬 〜 5月上旬</td>
                    </tr>
                    <tr>
                        <td>収穫時期</td>
                        <td>10月中旬 〜 11月下旬</td>
                    </tr>
                    <tr>
                        <td>栽培難易度</td>
                        <td>★★☆☆☆（初心者向け・水やりが肝心）</td>
                    </tr>
                </tbody>
            </table>
        </section>

        <div https://saijo-ah.esnet.ed.jp/class="btn-container">
            <!-- 修正箇所：ボタンの文言を指定の「ホーム | 愛媛県立西条農業高等学校」に変更しました -->
            <a href="https://saijo-ah.esnet.ed.jp/" target="_blank" class="btn btn-school">ホーム | 愛媛県立西条農業高等学校</a>
            
            <a href="https://www.sakataseed.co.jp/enengei/howto/vegetable/satoimo/index.html" target="_blank" class="btn btn-栽培">サトイモの栽培方法（サカタのタネ）</a>
        </div>
    </div>

</body>
</html>
