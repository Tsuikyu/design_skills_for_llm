# Design Skills for LLMs

A collection of 21 portable design skills for LLM agents. The guides cover
product design systems, retro interfaces, historical movements, and regional
traditions across illustration, graphic design, UI, and app development.

Each skill is written in English and uses the
[Agent Skills format](https://agentskills.io/specification): a folder containing
a `SKILL.md` file with YAML metadata and Markdown instructions. The files can
also be read directly by an assistant that accepts Markdown. No particular
model, operating system, account, or tool API is required to read the guides.

## Included skills

| Group | Skill |
| --- | --- |
| Brand | [Apple Human Interface Guidelines](skills/apple-design/SKILL.md) |
| Brand | [Google Material Design](skills/google-design/SKILL.md) |
| Brand | [Microsoft Fluent 2](skills/microsoft-design/SKILL.md) |
| Brand | [IBM Carbon](skills/ibm-design/SKILL.md) |
| Brand | [Atlassian Design System](skills/atlassian-design/SKILL.md) |
| Brand | [Ant Design](skills/antdesign-design/SKILL.md) |
| Brand | [Sony Design](skills/sony-design/SKILL.md) |
| Brand | [Samsung One UI](skills/samsung-design/SKILL.md) |
| Retro | [1980s synthwave and retro computing](skills/1980s-synthwave-design/SKILL.md) |
| Retro | [1990s computers and game consoles](skills/1990s-old-computer-and-game-console-design/SKILL.md) |
| Retro | [2000s Aqua and Frutiger Aero](skills/2000s-aero-design/SKILL.md) |
| Retro | [2010s minimal flat](skills/2010s-minimal-flat-design/SKILL.md) |
| Historical | [Art Nouveau](skills/art-nouveau-design/SKILL.md) |
| Historical | [Bauhaus](skills/bauhaus-design/SKILL.md) |
| Historical | [Swiss International Typographic Style](skills/swiss-international-typographic-design/SKILL.md) |
| Historical | [Art Deco](skills/art-deco-design/SKILL.md) |
| Historical | [De Stijl](skills/de-stijl-design/SKILL.md) |
| Historical | [Russian Constructivism](skills/russian-constructivism-design/SKILL.md) |
| Historical | [Traditional Japanese design](skills/traditional-japanese-design/SKILL.md) |
| Historical | [Memphis Group](skills/memphis-group-design/SKILL.md) |
| Historical | [Scandinavian and Nordic design](skills/scandinavian-nordic-design/SKILL.md) |

The guides include layout, spacing, color, typography, materials, motion,
application examples, CSS starting points, and implementation checklists.

## Usage

Clone or download this repository:

```shell
git clone https://github.com/Tsuikyu/design_skills_for_llm.git
```

- **Direct use:** provide the selected `skills/<name>/SKILL.md` as context to
  an assistant, together with the target medium and project requirements.
- **Agent Skills-compatible applications:** copy the selected skill folder into
  the application's configured skills directory. Keep its `references/`
  folder alongside `SKILL.md` when present.
- The 2010s guide has a separate dialect reference covering Metro, iOS 7, early
  Material, Ableton Live, Adobe Creative Cloud, and Razer gaming minimalism.

Choose a style before applying its guidance. Historical and retro styles
preserve period character; use a hybrid when a combination is intended.

## Notice

These independent summaries do not replace official design-system
documentation or imply endorsement. Published values and reconstructed
conventions are identified in each guide; check the cited sources for the
specific version and component being implemented.

Referenced logos, fonts, artwork, trademarks, and external documentation retain
their own terms. This repository does not grant rights to third-party assets.

This work is AI slop. The creator and all related parties accept no responsibility for any use.

## License

CC0 1.0 Universal (Public Domain Dedication). See [LICENSE](LICENSE).

---

## 日本語

LLMエージェント向けの、21種類のデザインスキル集です。ブランドのデザインシステム、
レトロなインターフェース、歴史的なデザイン運動、地域の伝統を扱います。
イラスト、グラフィック、UI、アプリ開発などに利用できます。

各スキルの本文は英語で、YAMLメタデータを持つMarkdownの `SKILL.md` として収録しています。
Agent Skills形式に対応するアプリで読み込めるほか、Markdownを読めるAIへの資料としても使えます。
資料を読むために、特定のAIモデル、OS、アカウント、ツールAPIは必要ありません。

### 収録スキル

| 分類 | スキル |
| --- | --- |
| ブランド | [Apple Human Interface Guidelines](skills/apple-design/SKILL.md) |
| ブランド | [Google Material Design](skills/google-design/SKILL.md) |
| ブランド | [Microsoft Fluent 2](skills/microsoft-design/SKILL.md) |
| ブランド | [IBM Carbon](skills/ibm-design/SKILL.md) |
| ブランド | [Atlassian Design System](skills/atlassian-design/SKILL.md) |
| ブランド | [Ant Design](skills/antdesign-design/SKILL.md) |
| ブランド | [Sony Design](skills/sony-design/SKILL.md) |
| ブランド | [Samsung One UI](skills/samsung-design/SKILL.md) |
| 年代系 | [1980年代シンセウェーブ・レトロコンピューター](skills/1980s-synthwave-design/SKILL.md) |
| 年代系 | [1990年代のコンピューター・ゲーム機](skills/1990s-old-computer-and-game-console-design/SKILL.md) |
| 年代系 | [2000年代のAqua・Frutiger Aero](skills/2000s-aero-design/SKILL.md) |
| 年代系 | [2010年代のミニマル・フラット](skills/2010s-minimal-flat-design/SKILL.md) |
| 歴史・伝統 | [アール・ヌーヴォー](skills/art-nouveau-design/SKILL.md) |
| 歴史・伝統 | [バウハウス](skills/bauhaus-design/SKILL.md) |
| 歴史・伝統 | [スイス・スタイル](skills/swiss-international-typographic-design/SKILL.md) |
| 歴史・伝統 | [アール・デコ](skills/art-deco-design/SKILL.md) |
| 歴史・伝統 | [デ・ステイル](skills/de-stijl-design/SKILL.md) |
| 歴史・伝統 | [ロシア構成主義](skills/russian-constructivism-design/SKILL.md) |
| 歴史・伝統 | [日本の伝統デザイン](skills/traditional-japanese-design/SKILL.md) |
| 歴史・伝統 | [メンフィス・グループ](skills/memphis-group-design/SKILL.md) |
| 歴史・伝統 | [北欧デザイン](skills/scandinavian-nordic-design/SKILL.md) |

レイアウト、余白、色、文字、素材、動き、応用例、CSSのたたき台、
実装チェックリストなどを収録しています。

### 使い方

このリポジトリをクローンするか、ZIPでダウンロードしてください。

```shell
git clone https://github.com/Tsuikyu/design_skills_for_llm.git
```

- **資料として使う場合**：選んだ `skills/<name>/SKILL.md` をAIに渡し、
  制作するものや要件を指定します。
- **Agent Skills対応アプリの場合**：選んだスキルのフォルダーを、
  アプリに設定されたスキル用ディレクトリへコピーします。
  `references/` がある場合は、`SKILL.md` と一緒にコピーしてください。
- 2010年代のスキルには、Metro、iOS 7、初期Material、Ableton Live、
  Adobe Creative Cloud、Razerの違いをまとめた別ファイルがあります。

先に使うスタイルを選んでください。歴史・レトロ系はその時代の特徴を保ち、
組み合わせたい場合にハイブリッドとして利用します。

### 注意書き

各スキルは独自の要約であり、公式ドキュメントに代わるものではありません。
各ブランドによる承認や推奨を示すものでもありません。
公式の数値と再構成した目安は各ファイルで区別しています。
実装するバージョンや部品に応じて、記載された出典を確認してください。

参照先のロゴ、フォント、作品、商標、外部ドキュメントには、それぞれの利用条件が適用されます。
このリポジトリによって、第三者の素材を利用する権利が与えられるわけではありません。

本作品はAIスロップです。ご利用に際して製作者および関係者は一切の責任を負いません。

### ライセンス

CC0 1.0 Universal（パブリックドメイン提供）。詳細は [LICENSE](LICENSE) を参照してください。

## Subtraction discipline

Every skill includes a "Subtraction discipline (AI UI anti-patterns)" section: AI-generated UI fails by addition, so critique the screen and delete more before presenting it. Style grammar stays; decoration added only to signal "designed" goes.
