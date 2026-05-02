# The King of Fighters: Maximum Impact 2

Mirror of [https://game.snk-corp.co.jp/official/kof-mi2/](https://game.snk-corp.co.jp/official/kof-mi2/), preserved as part of the [fgcmirror](https://github.com/fgcmirror) project.

Live at <https://king-of-fighters-maximum-impact-2.fgcmirror.com>.

## Source

- **Original URL**: <https://game.snk-corp.co.jp/official/kof-mi2/>
- **Original host**: `game.snk-corp.co.jp`
- **Captured at**: 2026-05-02T21:46:44.628314Z
- **Tool**: `wget`

## Snapshots used

- **Captured live** from <https://game.snk-corp.co.jp/official/kof-mi2/> on 2026-05-02T21:46:44.628100Z.

## Notes

Captured directly from the live SNK server (untouched since 2010 per Last-Modified headers). The site is a Flash-driven SPA: a single index.html embeds img/base.swf, which dynamically loads section SWFs (img/<lang>_<section>.swf, img/<section>.swf) plus character profiles (chara/sel_<name>.swf, chara/<lang>_<name>.swf), special-move clips (sp_move/<name>0[1-4].swf), story panels (story/<name>_story_<lang>.swf), system pages (system/<lang>_system[1-6].swf), promo events (event/event[1-3].swf), CM videos (img/cm_movie[1-3].swf), screenshots (ss/pict[1-180].jpg), the secret roster (secret/), and topics/news data (topics.txt, topics_e.txt). All discovered by decompiling each SWF with JPEXS ffdec and harvesting loadMovie/loadVariables/getURL refs (CLAUDE.md §5d). Movie downloads (movie/mission0[1-2].{exe,sit}, movie/vs_movie[01-23].{exe,sit}) preserved as offered by the original site. To make the Flash playable in modern browsers, the mirror bundles Ruffle (https://ruffle.rs) under /system/ruffle/ with autoplay and allowscriptaccess=always so the SWF can call back into javascript:novel(N) for the novel popups. Embedded SWF media (images, audio, fonts) is also extracted into _assets/ for browseability on GitHub. Source pages were Shift_JIS, transcoded to UTF-8. Two SWFs (img/chara.swf and img/secret.swf) were patched to replace the deprecated AS2 form `loadMovie(url, "target_string")` with the modern `target.loadMovie(url)` form, because Ruffle silently fails on the string-target variant when the target is a nested MovieClip placeholder. The originals are preserved at _meta/patches/{chara,secret}.original.swf for audit. Fix: changed `loadMovie(url, "profile")` → `_loc1_.profile.loadMovie(url)` and `loadMovie(url, "selectChara")` → `this.selectChara.loadMovie(url)` in the charaProfile/select functions. Audio: img/opening.swf is silent by design (no DefineSound or SoundStreamHead tags). img/base.swf has 3 UI SFX (cursol/kettei/cansel) triggered by mouseover/click on menu buttons. Each sp_move/*.swf has one MP3 (character voice clip).

- 9 asset(s) could not be recovered from any Wayback snapshot:
  - `story: 11 chapters never had all language variants — story/a-ralf_story_c.swf, story/c-kyo_story_c.swf, story/fio_story_c.swf, story/hanzou_story_c.swf, story/karate_story_c.swf, story/lilly_story_c.swf, story/richard_story_e.swf, story/richard_story_c.swf, story/geese_story_e.swf, story/hyena_story_e.swf, story/w-wolf_story_e.swf (all 404 on live; SWFs gracefully no-op when the file is missing)`
  - `event/event[4-6].swf — eventMax=3 in base.swf, so only 1-3 exist`
  - `img/cm_movie[4-10].swf — only cm_movie[1-3].swf exist on the live server`
  - `img/c_diary.swf, img/e_diary.swf, img/c_promo.swf, img/e_promo.swf — diary and promo only have Japanese versions`
  - `img/_topics.swf — literal substring referenced from base.swf, but actual files are <lang>_topics.swf`
  - `/goods/goods13.php — SNK Playmore goods page (404 on live)`
  - `enquete/form_index.php — survey backend (PHP, gone)`
  - `/inquiry/mmbb.php — service-end notice page (404 on live; link rewritten to www.snk-corp.co.jp homepage)`
  - `/__utm.js — Google Analytics tracking, intentionally stripped`

## Contributing

Found a missing asset or better version?

Feel free to open a PR.
