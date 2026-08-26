# Chimelab — Official Organization Website

IRIAM Vライバー事務所「Chimelab（キメラボ）」の目的、所属ライバー、支援内容、応募導線をモバイルでも分かりやすく届けるために制作したWebサイトです。

[Live Site](https://chimelabhomepage.netlify.app/) · [Official X](https://x.com/chimelab_)

## Overview

This is a real organization website built around Chimelab's “laboratory of individuality” concept. The implementation translates brand requirements into a multi-page information architecture, responsive navigation, creator profiles, support information, and an application flow.

単なるHTML/CSSの練習ではなく、組織の世界観と訪問者の目的を両立させるために、情報設計、モバイル導線、コンテンツ表現を調整した制作実績です。

## Purpose

- 初めて訪れた人に事務所のコンセプトを伝える
- 所属ライバーの個性と活動リンクへ短い導線を作る
- サポート内容を整理し、応募前の不安を減らす
- スマートフォンから応募フォームまで迷わず移動できるようにする

## UI / UX design

- 研究所を想起させる色・背景・タイポグラフィでブランドを統一
- 共通headerを分離し、各ページから同じnavigationを利用
- モバイル幅ではhamburger menuへ切り替え、主要導線を維持
- profile/cardをクリックして情報を切り替えるinteractive content
- `Apply` ページからGoogle Formsへ明示的に誘導
- PCとスマートフォンの両方を前提に余白・文字サイズ・画像比率を調整

## Pages

| Page | Purpose |
| --- | --- |
| `public/index.html` | ブランドと主要コンテンツの入口 |
| `public/content.html` | 所属コンテンツをcard interactionで表示 |
| `public/support.html` | 活動支援の説明 |
| `public/research.html` | プロジェクト/活動情報 |
| `public/apply.html` | 応募条件と外部フォームへの導線 |
| `public/liver-*.html` | 個別ライバープロフィール |

## Architecture

```mermaid
flowchart TD
    A[Visitor] --> B[Responsive static pages]
    B --> C[Shared header fragment]
    B --> D[Profile and support content]
    B --> E[Mobile navigation]
    D --> F[External creator platforms]
    B --> G[Google Forms application]
```

## Tech stack

- Semantic HTML
- CSS with responsive breakpoints and custom visual assets
- Vanilla JavaScript for shared navigation and interactive content
- Google Fonts and local font assets
- Netlify deployment

## Getting started

No build step is required for this repository snapshot.

```bash
git clone https://github.com/LIAR0309/Chimelab.git
cd Chimelab
python -m http.server 8000
```

Open `http://localhost:8000/public/index.html`.

## Design / engineering decisions

- **Static-first delivery:** Content pages stay deployable without a database or server runtime.
- **Shared navigation fragment:** Each page fetches `header.html` so navigation can be maintained in one place.
- **Direct application handoff:** Applications remain in Google Forms instead of introducing a custom backend that would collect sensitive data.
- **Mobile-first navigation:** The header collapses to a touch-friendly menu at narrow widths.

## Repository status

This independent repository is the intended canonical portfolio location, but it contains an earlier site snapshot. A newer, structurally different snapshot also exists in `LIAR0309/artifact/web/Chimelab`. The histories have not been destructively merged. Reconciliation is a documented next step so the deployed version, canonical source, and archive remain traceable.

## Limitations

- Automated browser tests and CI are not yet included.
- The shared-header `fetch()` requires HTTP serving; opening HTML directly with `file://` will not work reliably.
- Seven image references in this historical snapshot currently have no tracked file. They were not copied from another location because ownership and intended production versions require confirmation.
- Some content and external profile links are time-sensitive and require periodic review.
- The repository contains organization branding, character images, and a custom font; redistribution rights are separate from source-code authorship.

## Future improvements

- Reconcile this snapshot with the newer archive copy and deployed site
- Add Lighthouse/accessibility checks and mobile browser regression tests
- Optimize large PNG assets and add explicit width/height metadata
- Add screenshots for desktop and mobile layouts
- Document content ownership and font/image licensing

## License

No blanket open-source license is granted for the brand, character artwork, photographs, or font assets in this repository. Contact the rights holder before reuse. A code-only license can be added after the asset boundary is documented.
