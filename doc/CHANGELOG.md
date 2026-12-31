# sevenx_themes_media changelog

## 1.5.109 (2026-12-31)

- Fixed: The language columns of the tag tables in share/db_schema.dba hold 64 bits, as eztags 2.4.39 has them, so a new installation can use tags in all 62 content languages and not only in the first 30. Existing sites get the columns from the upgrade of eztags.

## 1.5.108 (2026-12-28)

- Fixed: The page of a YouTube, Vimeo or Dailymotion video shows the preview image from the first view on. The image was fetched and stored on the first view, but that view showed the neutral placeholder, and the view cache kept it.

## 1.5.107 (2026-12-28)

- Added: The layout blocks list (list, grids, featured grid), gallery (slider, sushi bar) and product highlight draw an item in the item view type it has of its own (explayouts 1.6: "View type and visibility" of an item in the layout editor). With an older explayouts every item has the block's, as before.
- Updated: The explayouts tables of share/db_schema.dba have the columns of explayouts 1.6 for the description of a layout, visibility, page cache, languages and item view types.
- Updated: The breadcrumb leaves out folders and containers below the root, which only group content, in the page and in its structured data; a front page has no breadcrumb. The same in the media, Twig and Smarty designs.
- Added: The table explayouts_layout_version (layout history) in share/db_schema.dba.
- Added: The license text of the font Inter, next to its files.
- Removed: Rows without a parent and the link rows of tags and URLs from the seed data; the content creates its own when it is imported.

## 1.5.106 (2026-12-21)

- Updated: The layout block "Product highlight" is offered only in siteaccesses that use the media design. Its definition says SiteDesigns[]=media, which explayouts 1.5.2 and later read: a siteaccess whose SiteDesign and AdditionalSiteDesignList[] do not name the media design (the starter design of cjw_themes_jumper, for one) no longer offers a block it has no template for. The media siteaccesses keep it whatever they are called, so the installers write nothing for it. With an older explayouts the block is offered everywhere, as before. Reported by vmeyke in #6.
- Updated: The explayouts tables of share/db_schema.dba carry the Exponential Layouts 1.5 columns (explayouts_layout.main_language_code, explayouts_rule.activate_with_layout, explayouts_block.uuid and its index) and the tables explayouts_block_parameter_translation and explayouts_share. A new installation creates the explayouts tables from this schema before the explayouts schema runs, so with 1.5.105 and earlier the first layout it loaded stopped on an unknown column on every engine. Use explayouts 1.5.2 or later with this version; an installation made before gets the columns from the explayouts update files.

## 1.5.96 (2026-11-11)

- Added: Generic node views of the media design (full, line, listitem, embed, embed-inline), so every content class shows in the media markup without a template or an override rule of its own. A class gets its own look by adding content/views/<view>/<class>.tpl. The generic full page shows the header, the first image, the intro, every other field with content, a form for the information collectors and a container's children, paged; it leaves out user accounts, passwords, two-step sign-in, page metadata, newsletter settings and empty fields.
- Added: Public pages in the media design for newsletter lists, virtual lists and editions (lists with a link to subscribe), instead of the newsletter extension's admin views.
- Added: The eng siteaccess has the same media rules as site; its ng pages fell through to the standard design.
- Updated: Every item view and view type the layout editor offers renders in every block: item views ending in _with_intro fall back to their base view ("Card (with intro)" drew an empty list), the list block's "Numbered list" and the title block's "default" view type draw again.
- Updated: Embeds in rich text and the embed node view draw the media design's embed views for every class; the embeds that list children draw them as lines or standard items.
- Updated: The line and embed node views of the ng classes draw their maintained item views, which fixes template errors in the line and embed views of ng_article, ng_recipe and others.
- Updated: Template errors fixed in ng_frontpage's standard view, ng_audio's, ng_banner's and ng_shortcut's embeds, the contact form's full view (outside a form post) and the video full view (a class without a description).
- Removed: The ezwebin override rules of the bold and bold_ger siteaccesses; the media design draws those classes itself.

Checked on the site, eng, bold, twig and smarty siteaccesses: every one of the 92 classes renders in every node view and item view, and every block in every view type with every item view, without a template error.

## 1.5.95 (2026-11-04)

- Updated: The form mail of the media design is the kernel's HTML mail with a plain-text part (Exponential kernels with notification.ini [MailSettings] HTMLLayout). The contact form keeps its subject, heading and reply address; both mails name the page that sent them and the form, object, node and collection below the answers. On an older kernel the mails are what they were.
- Updated: The media mail layout prints an answer its "info" view has already escaped as it is (no more "Visitors&lt;br/&gt;Members" or "&amp;nbsp;" in a form mail), and it takes the kernel layout's other inputs (preheader, code, paragraphs, outro, site name, the mail gate's footer mark).
- Updated: An answer typed on several lines keeps its line breaks on the result page and in the HTML part of the form mail.

## 1.5.94 (2026-11-03)

- Updated: The header search suggests content while typing, and the search page has filters, as on every Exponential site design.

## 1.5.93 (2026-11-03)

- Updated: The Smarty page layout tests a key before it reads it. Smarty's and() evaluates every argument, so is_set($el_layout.zones) read a key of false when no layout resolved and logged "Trying to access array offset on false" on many pages. The layout, the view mode and the node id are now read inside nested conditions, with the native isset().

## 1.5.92 (2026-10-31)

- Added: The focal point an editor sets on an image (Exponential 6.0.15 and later) decides which part of it the media design shows where it cuts the image to fit (object-fit: cover): the cards and teasers (content/parts/item_image), the hero and about components (explayouts/block/component/_picture), the gallery grid, the thumb gallery and the slides, in .tpl, .stpl and .twig. The image gets data-focal-x and data-focal-y (whole percent of what its alias shows, moved into the crop rectangle when the image has one) from the new exp_focal_point operator, and the new stylesheet exp-focal-point.css, packed with the others, turns them into object-position. No script and no style attribute: the position is right from the first paint and nothing in the layout moves. An image without a focal point, and every image on a kernel without focal points, is printed exactly as before.

## 1.5.91 (2026-10-31)

- Updated: The speed card of the tour no longer says Apache is often ahead when pages are rendered past every cache (it is not, once the benchmark measures what a visitor gets), and it names how many runs the numbers are the median of.

## 1.5.90 (2026-10-31)

- Updated: The edit form's field style and the dark modes' field colors no longer reach the Tiptap toolbar's paragraph/heading list, so it keeps the editor's own compact look (20px high, 11px text, the toolbar's light blue) next to the toolbar buttons in light, dark and darker, instead of a 40px, full-size field in white on black.

## 1.5.89 (2026-10-31)

- Updated: The edit form's button style no longer reaches into the rich text editors' toolbars, so the TinyMCE 8 toolbar buttons show their icons again on the site designs and the Tiptap toolbar keeps its own compact buttons (in light, dark and darker).

## 1.5.88 (2026-10-31)

- Updated: The consent history at the bottom of the e-mail preferences
  (mailpreferences/settings) and of an administrator's view of a user
  (mailpreferences/admin/user/<id>) is a timeline in .tpl, .stpl and .twig:
  each change is an event of Security activity with what changed and in
  which category, when and where, and the text the person saw quoted below
  it; a green edge marks a consent given, a yellow one a consent withdrawn
  or waiting, a red one a block or an erasure. The newest five are shown,
  the older ones fold out, and the administrator's view links to all the
  user's records in the consent log. It was a five-column table whose
  columns were squeezed into long, almost unstyled lines.
- Updated: The consent log (mailpreferences/admin/consent) is drawn
  on-model in all three engines: the filter is an account card with its
  fields in a grid, the date fields included, and the records are the same
  timeline with the person and the IP address, 50 to a page with the
  design's pager. It was a seven-column table that ran past the card.
- Updated: The other e-mail preference administration pages are drawn
  on-model in .tpl, .stpl and .twig. Categories
  (mailpreferences/admin/categories) shows each category as a card of Your
  devices with its kind as a badge, its description and the facts list
  (how often, confirmation, defined in), and the form to edit one or make a
  new one with the account fields and check boxes. The suppression list
  (mailpreferences/admin/suppression) puts Check an address and Add an
  address side by side, with outlined Lift buttons in the list and the
  design's pager. A user (mailpreferences/admin/user) is an account card
  with the yellow-underlined names of the users found. They used the
  kernel's templates, whose layout classes the media design does not load:
  a six-column table squeezed into a narrow column, the forms one below
  the other and the check boxes run together on one line.

## 1.5.87 (2026-10-31)

- Updated: The "My account" link above API access (apikey/list) has the
  yellow underline of the other account pages, in .tpl, .stpl and .twig. Its
  column lacked the account class that carries the account colors, so the
  link was drawn without the line.
- Updated: The "Find another user" link above an administrator's view of a
  user's e-mail preferences has the same yellow underline, in all three
  engines, for the same reason.
- Updated: The tabs of the e-mail preference administration (Status,
  Categories, Suppression list, Consent log, A user) are the media design's
  pill tabs, as on Security activity, in .tpl, .stpl and .twig, in light,
  dark and darker; the current page is the yellow pill. They were a plain
  bulleted list, because the media design does not load the kernel's styles
  for them. The pill row's spacing uses logical properties, so it reads the
  same in right-to-left languages.
- Updated: The buttons of the e-mail preference pages read in the dark and
  darker modes: "Turn off all optional e-mail" and the other dark buttons
  were white text on a near-white button, and the yellow "Save" buttons
  light text on yellow. Their colors now come from account tokens with a
  value for each mode (the text on ink, the hovered ink, the button paper,
  the text on yellow); every button state measures at least 4.5:1.
- Updated: The administrators' e-mail preference status
  (mailpreferences/admin/status) is drawn on-model in .tpl, .stpl and .twig:
  the problems as account notices, the figures as the tiles of Security
  activity, the sender details, the settings in use and the related pages
  in account cards, the settings as the account facts list. It was a set
  of plain bulleted lists.

## 1.5.86 (2026-10-31)

- Added: My bookmarks (content/bookmark) in the media design, in .tpl, .stpl
  and .twig: the overview, the folders with New folder, the folder shown with
  Rename, Move and Remove folder, the search and the order, the bookmarks of
  items and of system pages as cards grouped by folder, Move up, Move down and
  the position in the folder, the number per page and the paging, and moving
  or removing the selected bookmarks. It replaced the kernel's unstyled page.
- Added: Security activity (user/security) in the media design, in all three
  engines: Secure your account, the counts, the filter, the events with "Was
  this you?", the paging and Download my sign-in data, in the account cards.
  It replaced the kernel's page, which followed the system's dark mode and
  showed the administration's orange links on the media site.
- Added: The profile (user/edit) links to Security activity and My bookmarks.
- Updated: The account pages (profile, Your devices, passkeys, password, the
  e-mail and notification settings, the edit form, Security activity, My
  bookmarks) follow the header's dark and darker modes: their cards, text,
  lines and notices take the mode's colors. They were drawn as light cards
  with black text on the dark page.
- Updated: API access (apikey/list) takes the media design's colors, square
  buttons and yellow primary button instead of the administration's orange,
  in light, dark and darker.

## 1.5.82 (2026-10-29)

- Updated: One copyright notice, Exponential Foundation and 7x.

## 1.5.81 (2026-10-29)

- Added: A color mode switch in the header of the media design, before the
  search button: light, dark, darker, or the system's mode (the default). The
  choice is kept in the browser and set before the page is drawn, so there is
  no flash of the light page; every part of the design has dark and darker
  colors, with text at 4.5:1 or more. The labels are in every catalogue.
- Updated: The user menu in the header says Cart instead of Basket.

## 1.5.80 (2026-10-28)

- Added: Translations into 110 more languages: afr-ZA, aka-GH, amh-ET, ara-SA,
  arc-IQ, asm-IN, aze-AZ, bel-BY, ben-BD, bho-IN, bod-CN, bos-BA, bul-BG,
  cat-ES, ceb-PH, che-RU, chi-CN, chi-TW, ckb-IQ, cym-GB, dsb-DE, ell-GR,
  eng-AU, est-EE, eus-ES, fas-IR, fil-PH, fin-FI, ful-SN, gla-GB, gle-IE,
  glg-ES, guj-IN, hau-NG, haw-US, hin-IN, hun-HU, huy-IL, hye-AM, ibo-NG,
  ind-ID, isl-IS, jav-ID, jpn-JP, kal-GL, kan-IN, kat-GE, kaz-KZ, khm-KH,
  kik-KE, kin-RW, kir-KG, kor-KR, kur-TR, lao-LA, lav-LV, lin-CD, lit-LT,
  ltz-LU, lug-UG, mai-IN, mal-IN, mar-IN, mkd-MK, mlg-MG, mlt-MT, mon-MN,
  mri-NZ, msa-MY, mya-MM, nep-NP, ori-IN, orm-ET, pan-IN, pcm-NG, pnb-PK,
  por-PT, pus-AF, ron-RO, run-BI, rus-RU, ser-SR, sin-LK, slk-SK, slv-SI,
  sna-ZW, snd-PK, som-SO, sqi-AL, srp-RS, sun-ID, swa-KE, syr-IQ, tam-IN,
  tat-RU, tel-IN, tgk-TJ, tha-TH, tir-ET, tuk-TM, uig-CN, ukr-UA, urd-PK,
  uzb-UZ, vie-VN, wol-SN, xho-ZA, yid-US, yor-NG and zul-ZA.
- Updated: The eng-US, fre-FR and ger-DE translations are complete.
- Updated: The buttons of the login, register and forgot password pages are
  spaced alike side by side and stacked.

## 1.5.79 (2026-10-26)

- Added: Your devices, Passkeys and Verify it's you pages in the media design.
- Updated: The login page offers passkey sign-in, and the Passkeys link shows
  only where the view exists.
- Updated: The account page links Passkeys and Your devices, as the standard
  design's account page does.
- Fixed: Translations that contradicted their language guide: wrong meanings,
  glossary breaches, forms of address, typos and English left in the text,
  from ekked's pull request #3.

## 1.5.75 (2026-10-21)

- Fixed: A layout mapping with a Route target applies on the media pages that
  are not content pages (search, user, a module of an extension). The
  pagelayout laid out content pages only, so a Route mapping never showed;
  on its other pages it now asks `fetch( 'explayouts', 'resolve_route_layout',
  hash() )`, which answers only for a rule with a Route target that names the
  page's module view (`content/search`, `user/*`). The path rules and the
  catch-all keep to content pages, as before. Needs explayouts 1.4.42.

## 1.5.74 (2026-10-21)

- Fixed: The media design loads the stylesheets other extensions add to
  `design.ini [StylesheetSettings] CSSFileList[]` and
  `FrontendCSSFileList[]`. They used to be ignored, because the pagelayout
  listed its stylesheets in `pagelayout/head/style.tpl` only. They now load
  after the theme's own files, in the same ezcss_load packer bundle, each
  file once.
- Updated: The theme's dead `CSSFileList[]` entries (`main.css`,
  `main.res.css`, `exponential.css`, `nexus_to_alpha.css`) are replaced by
  `MediaReplacedCSSFileList[]`, which keeps them and the simple theme's base
  styles off the media pages, as before.
