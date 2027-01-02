# Hi, I'm syumari 👋

I'm based in Tokyo, Japan, with a background in infrastructure engineering. I run [gensokyo.town](https://gensokyo.town/deck/@syumari), a Mastodon community, and contribute to open-source software I use every day.

I like tracking down small details that make a big difference. Why does a taskbar widget vanish when the GPU goes idle? Why does a video’s mute button still work when I can’t see it? These are the kinds of questions that get me reading source code.

**[Fediverse](https://gensokyo.town/deck/@syumari) · [X](https://x.com/syumari_sky) · [Bluesky](https://bsky.app/profile/syumari.blue) · [Pull requests](https://github.com/pulls?q=is%3Apr+author%3Asyumari) · [Issue reports](https://github.com/issues?q=is%3Aissue+author%3Asyumari)**

## 🌏 From following global conversations to contributing in Japanese

[X-Posed](https://github.com/xaitax/x-account-location-device) caught my attention because I follow AI and technology discussions on X. I love discovering where an idea has traveled, especially when someone halfway around the world responds to something I wrote.

In [draft PR #115](https://github.com/xaitax/x-account-location-device/pull/115), I introduced the browser’s built-in WebExtension i18n API for the extension manifests and popup, with 58 messages each in English and Japanese. The maintainer tested the Japanese popup in Chromium and Firefox and [invited me to take on the Japanese translations](https://github.com/xaitax/x-account-location-device/pull/115#issuecomment-8289978358).

[Our next steps](https://github.com/xaitax/x-account-location-device/pull/115#issuecomment-8299311818) include validating every locale, supporting language-specific plural forms, and letting translators choose the word order of complete sentences.

## 🛠️ Selected contributions

| Project | What I worked on |
| :--- | :--- |
| **[BatteryHub](https://github.com/ferloom/Wireless-Device-Battery-Monitor)** | [Improved Japanese text and Windows behavior](https://github.com/ferloom/Wireless-Device-Battery-Monitor/pull/1210). Traced a [disappearing temperature widget](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues/1431) to idle GPU polling and [proposed a fix](https://github.com/ferloom/Wireless-Device-Battery-Monitor/pull/1439) I tested on my Radeon RX 9070 XT. |
| **[Framegen](https://github.com/MONZikWasTaken/Framegen)** | [Preserved Niconico’s video controls](https://github.com/MONZikWasTaken/Framegen/pull/44) and [added Japanese and Simplified Chinese](https://github.com/MONZikWasTaken/Framegen/pull/47). On X, I traced invisible controls to the canvas stacking order and [proposed a fix with a regression test](https://github.com/MONZikWasTaken/Framegen/pull/90). |
| **[RustWTM](https://github.com/RustWTM/RustWTM)** | [Refined compact layouts and Japanese labels](https://github.com/RustWTM/RustWTM/pull/16). [Reworded Defender messages](https://github.com/RustWTM/RustWTM/pull/39) so users can tell whether a scan found no threats or never ran. |
| **[Prism Download Manager](https://github.com/FortoGraphy/prism-download-manager)** | [Contributed Japanese localization](https://github.com/FortoGraphy/prism-download-manager/pull/228) for the desktop app and browser extension, plus a Windows path fix. [Included in v1.3.0](https://github.com/FortoGraphy/prism-download-manager/pull/228#issuecomment-7378952673). |
| **[Strata](https://github.com/Niko1221/Strata)** | [Localized monitor status messages and shortened Japanese labels](https://github.com/Niko1221/Strata/pull/11101) to fit the local AI interface. |
| **[X-Deck](https://github.com/sergio-farfan/x-deck)** | Proposed [localization in four languages](https://github.com/sergio-farfan/x-deck/pull/1) and [independent font sizes for columns and the reading pane](https://github.com/sergio-farfan/x-deck/pull/2). |

<details>
<summary><strong>🔍 More bug reports and investigations</strong></summary>

- **fastsh** — Investigated deadlocks, configuration corruption, and shell safety ([issues #2](https://github.com/QwinkleTee/fastsh/issues/2) through [#6](https://github.com/QwinkleTee/fastsh/issues/6)).
- **FlyHigh Engine** — Reported [Vulkan device loss with cooperative matrices](https://github.com/getflyhigh/flyhigh-engine/issues/16) on the RX 9070 XT.
- **Framegen** — Reported a [Windows HDR gradation issue](https://github.com/MONZikWasTaken/Framegen/issues/62).
- **Sonoba** — Reported a [blank screen when running with RTSS](https://github.com/paisu-supai/sonoba/issues/1).
- **Meltype** — Reported a [Japanese IME conversion issue](https://github.com/meltype/Meltype/issues/1614).

</details>

## 🧰 How I work

- **Debugging** — I reproduce issues on Windows 11 Pro with an AMD Radeon RX 9070 XT, trace the behavior through the code, and share what I tested and what still needs verification.
- **Localization** — I use AI with custom Agent Skills for Japanese phrasing, technical terminology, and UI constraints. I personally review every Japanese string before submitting a PR.

<details>
<summary><strong>🇯🇵 日本語で自己紹介</strong></summary>

東京在住のしゅまりんです。インフラエンジニアとしての経験を生かしながら、Mastodonのコミュニティ [gensokyo.town](https://gensokyo.town/deck/@syumari) を運営しています。

普段使っているソフトで「あれ？」と思ったら、再現条件を探してソースコードを読み、原因がわかったら修正を提案しています。日本語化で大切にしているのは、画面を見た人が「今どういう状態で、次に何をすればいいか」を自然に読み取れることです。

世界のどこかで自分の発信が誰かに届いたり、遠くにいる人の言葉に自分が心を動かされたり。そんなつながりを感じさせてくれたX-Posedが、今度は作者さんと一緒に多言語対応を考えるきっかけになりました。

</details>
