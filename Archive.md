## 20220719
進捗: https://github.com/humminghorse/pet-wear/pull/7

今日やったこと
- テーブル
  - https://developer.mozilla.org/ja/docs/Web/HTML/Element/tbody
  - https://developer.mozilla.org/ja/docs/Web/HTML/Element/colgroup
- グリッドレイアウト
  - https://developer.mozilla.org/ja/docs/Web/CSS/grid-template-columns
  - https://developer.mozilla.org/ja/docs/Web/CSS/CSS_Grid_Layout
- box-sizing
  - https://developer.mozilla.org/ja/docs/Web/CSS/box-sizing

次にやること
- グリッドレイアウトのコンポーネントを使ってみる
  - stepsを会員登録手順に入れて、上書きで変更してみる？
  https://daisyui.com/components/steps/

その次にやること
- フォーム(会員登録用?)をつくる
  - まずは、各FormタグのHTMLを使ってレイアウトして、HTML構造やスタイルを理解する
  - 次に、コンポーネント化時のv-modelの更新、表示する値を理解して、それぞれにFormコンポーネントを作成する
    - inputテキスト関連(type=text,number,date,datetime-local,email,passwordなど）
    - textarea
    - checkbox/radio
    - select/option

## 20220712
進捗: https://github.com/humminghorse/pet-wear/pull/6 

今日やったこと
- Semantic Elements（セクショニングタグ）
  - 今の時点では、深く考えず、header/main/footer/nav程度のセクショニングタグを入れましょう
  - 「Semantic Elements」とも呼ばれるようです（今更、すみません...）
    - 参考記事
      - [HTML Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp)
      - [HTML5/最新のセマンティックウェブの書き方や使い方を徹底解説](https://foreignwebdesigner.com/semantic-web)
  - Webアクセシビリティについて考える
    - アクセシビリティの参考記事
      - [mdn:Accessibility (アクセシビリティ)](https://developer.mozilla.org/ja/docs/Glossary/Accessibility)
      - [Webアクセシビリティとは？](https://weba11y.jp/basics/accessibility/accessibility_index/)
      - 国際的なアクセシビリティ標準　[WCAG standard](https://www.w3.org/TR/WCAG21/)
    - WAI-ARIAの参考記事など
      - [mdn:WAI-ARIAの基本](https://developer.mozilla.org/ja/docs/Learn/Accessibility/WAI-ARIA_basics)
      - [わかりやすい「WAI-ARIA 1.0」仕様解説書](https://www.amazon.co.jp/%E3%82%8F%E3%81%8B%E3%82%8A%E3%82%84%E3%81%99%E3%81%84%E3%80%8CWAI-ARIA-1-0%E3%80%8D%E4%BB%95%E6%A7%98%E8%A7%A3%E8%AA%AC%E6%9B%B8-%E5%A4%A7%E8%97%A4-%E5%B9%B9-ebook/dp/B016XKNV9M)
    - フロントエンド（テスト・QA・アクセシビリティ）
      - アプリ・サービスで、QAエンジニアリングが注目されつつある中、テストの項目として、アクセシビリティも含まれる場合が増えてきている
      - [テスト・パフォーマンス・アクセシビリティ・セキュリティの4大品質に取り組むメルペイのフロントエンドチーム](https://engineering.mercari.com/blog/entry/20220209-7dbffabb5e/)
- 画像のアスペクト比対応（正円の画像にしたい）
  - [mdn/cssプロパティ・aspect-ratio](https://developer.mozilla.org/ja/docs/Web/CSS/aspect-ratio)
  - [tailwind/aspect-ratio](https://tailwindcss.com/docs/aspect-ratio)
    - Safariも行けそうでした [caniuse/aspect-ratio](https://caniuse.com/?search=aspect-ratio)
      - cssのプロパティが使えるブラウザを確認するには[caniuse](https://caniuse.com/)を使いましょう
  
## 20220705
今日やったこと
- レスポンシブレイアウトと余白
  - @mediaと@screen（Tailwind）
  - object-fit（画像）
  - gap/margin/padding
  - position stickyとfixed
- HTMLとCSSの教科書
  - 第11章　P247 相対配置と絶対配置
次回
- レスポンシブ続き
Stickyの説明サイト
https://coliss.com/articles/build-websites/operation/css/css-position-sticky-how-it-really-works.html

## 20220628
- [進捗](https://github.com/humminghorse/pet-wear/pull/3)
  - コーディネート詳細のレスポンシブ対応
- 共有会で説明したこと
  - daisyUIの[navbar](https://daisyui.com/components/navbar/)のレイアウト解説
    - Flexboxのレイアウト（w-1/2 & flex-shrink-0 & w-1/2 パターン）
  - 小技編：@media screen and (max-width: **px)の使い方
  - SEO的な部分含めて：空白文字をレイアウトで使わないように気を付ける
  - セクショニングタグ
  - リセットCSSの概念や種類
    - [参考：概念の説明記事](https://skillhub.jp/blogs/285)
    - [Tailwind preflight 1.9日本語](https://tailwindcss.jp/docs/preflight)
    - [Tailwind preflight 3.x英語](https://tailwindcss.com/docs/preflight)
        - Tailwindでは、[modern-normalize](https://github.com/sindresorhus/modern-normalize)使ったTailwind用のリセットをBaseスタイルとして採用
  - Gridレイアウトに向けて、Tableタグの使い方の説明
    - HTML&CSSの教科書
      - 第10章 フォームとテーブル
         - 3.テーブル関連の要素
- 次までの課題
  - 他のページをレスポンシブにする
    - タブのレスポンシブ対応が難しそう
    - [ヒント：これの左のメニューをSP時のみ採用してみるもありかなと思います](https://daisyui.com/components/navbar/#navbar-with-dropdown-center-logo-and-icon)
  - セクショニングタグを入れる
    - ヘッダー
    - ナビゲーション(パンくずとかタブとか)
      - タブは難しいはず(メニューになる？)
    - メイン
    - フッター
  - テーブルをどこかに作る
    - テーブルに適したコンテンツを考える
    - tailwindでもdaisyでも
    - https://tailwindcss.com/docs/border-collapse
    - https://daisyui.com/components/table/

## 20220621
- [進捗](https://github.com/humminghorse/pet-wear/pull/2)
  - ペット一覧
  - ペット詳細
- 共有会でフィードバックをもらったやりたいこと
  - パンくずリストを追加したい
  - CoordinateListItemのコンポーネントを分割(するか中に分岐を入れるか)して、ボタンを出し分け
  - フィルターに「全部」を追加して、リセットできるようにする
  - 着用中のアイテムボタンは要らないので削除して、アイテム画像からリンクさせる
  - 「この子の他のコーディネートを見る」ボタンは削除して、ペットの名前とかアイコン？でリンクさせる
  - フィルターの選択肢もアイコンにしたい
    - 猫、犬
    - 色
- 共有会で説明したこと
  - HTML&CSSの教科書
    - 第7章 ページ内の構造
       - 1.基本構造を示す要素（article/aside/section/header/footer/main/address）
    - 第8章 フレキシブルボックスとグリッド
       - 1.表示形式を変えるプロパティ
       - 2.フレキシブルボックスレイアウトの基本
       - 4.メディアクエリー
  - [TailwindCSS Customizing Screens](https://tailwindcss.com/docs/screens)
  - [CSSピクセルとデバイスピクセル](https://webdesign-abc.com/tech/resolution-list/)
- 次までの課題
  - コーディネート詳細をレスポンシブにする
    - ポイント
      - スマホで書いた設定を消さないといけない(余白など)
    - [参考：TailwindCSS レスポンシブデザイン](https://tailwindcss.jp/docs/responsive-design)


## 20220614
- [進捗](https://www.figma.com/file/8LFt6E3hpW9w9i1Ejo5xMw/WireFramePractice?node-id=135%3A250)
    - サイトマップ・ワイヤーフレームを作成
- 共有会でやったこと
    - ワイヤーフレームとサイトマップの確認
        - BtoCサイトなので、トップページはサイトとして見せたいコンテンツを考える
        - それぞれの画面からの相互リンク状態を意識する
        - Global CSSを使う場合は、ワイヤーフレームなどを俯瞰しながら、命名ルールを検討する
    - 今後の進め方の相談
        - ペット一覧・詳細を作成
        - レスポンシブ
        - アイテム・ブランド部分の作成
        - メニュー（レスポンシブ）
    - HTML&CSSの教科書
        - 第4章：ページ全体の枠組み（viewportの設定）
        - 第6章：CSSの適用先の指定方法（VueのScopedCSSのカラクリの説明）
- 次までの課題
    - ペット一覧・詳細を作成

## 20220607
- [進捗](https://github.com/humminghorse/pet-wear/pull/1)
    - コーディネート一覧・詳細作成
    - サイトの全体的な構成を調整
- 共有会でやったこと
    - 状態によって変化するスタイルの設定方法
    - サイトマップとルーティングを検討
    - スタイルガイドのススメ（CSS設計の本より）
- 次までの課題
    - ルーティング（ページ切替）を含めたサイトマップの作成
    - 時間があれば、簡単なワイヤーフレームまたは、上記の一部を作成する

## 20220531
- 共有会でやったこと
    - object-fit（画像の高さを揃える）
    - hover時の挙動（ellipsis/max-widthなど）
    - CSSセレクタと詳細度
    - 名前空間的接頭辞（CSS設計：p.98付近）
    - CSS設計の本の参考ページ
        - Sassのセレクタの入れ子 p.183付近
        - Sassの子孫セレクタ p.184付近
- 次回作成部分
    - コンポーネント分け
    - 時間あれば、formタグを使った実装

## 20220524
- 進捗
    - コーディネート一覧・詳細作成
- 共有会でやったこと
    - JSON内の改行コードの書き方の調整
    - TooltipをdaisyUIを使って作る概要を説明
    - 疑似要素の説明（mdn使用）
- 今後の進め方の検討
    - 理論的な部分
    	- ざっくりつかむ CSS設計
    		- 毎回10分程度深ぼる
		- プロを目指す人のHTML&CSSの教科書 [HTML Living Standard準拠] 
			- 発売されたら、使えそうな部分を検討して、CSS設計と同様に深ぼる
    - 実装部分
    	- コンポーネントとしてスタイルが実現されているか確認する
    		- コンテンツ用のデータの作成
    		- コンテンツ用のデータの表示
    		- 絞り込みなどコンテンツ用データを使ったインタラクティブな表示

## 20220517
- 進捗
    - コーディネート一覧・詳細作成
- 共有会でやったこと
    - flexbox
      - shrink-0
      - gap-*
    - margin・padding・gapの違い
    - object-fit（object-cover）
    - chrome devツール・computedの使い方
    - daisyUIのclassの説明

## 20220510
- 進捗
    - コーディネート一覧作成
- 共有会でやったこと
    - コーディネート一覧のレイアウトの崩れを調整
	- Flexbosの説明　[チートシート](https://www.webcreatorbox.com/tech/css-flexbox-cheat-sheet)
    - [Heroicons](https://heroicons.com/)のススメ

## 20220426
- [daisyUI example repositories](https://daisyui.com/docs/install/)を使って、CSSクラスの付け方などを説明
	- flexbox/marginなど
- 次回から、どんなページを作っていきたいか確認
	- [WEAR](https://wear.jp/)をペット用に仕立てたサイトを作成