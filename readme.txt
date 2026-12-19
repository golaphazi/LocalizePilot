=== LocalizePilot – AI Translation & Multilingual SEO ===
Contributors: golammostafa95
Tags: translation, multilingual, ai translation, deepl, woocommerce translation
Requires at least: 6.2
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.7
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Translate WordPress posts, pages and WooCommerce products with AI. Edit each language in Gutenberg, Elementor or Bricks and add a language switcher.

== Description ==

[LocalizePilot](https://localizepilot.com/) is a WordPress translation plugin for multilingual websites and WooCommerce stores. Generate a translation, open it in the editor you already use, and refine the wording for your audience. Each language version stays linked to the source so you can see which translations need attention after an update.

[youtube https://www.youtube.com/watch?v=Bt-qGxbeO5I]

= Edit translations in Gutenberg, Elementor and Bricks =

In the WordPress block editor, you can rewrite headings, change button links and choose different images for each language. For example, a French tutorial can show screenshots of the French dashboard while the English page keeps its original images.

For pages built with Elementor or Bricks, LocalizePilot copies the layout and translates supported text such as headings, captions and accordion items. Open the translated page in the same builder to adjust the wording or layout.

Track progress with four translation statuses. **Automatic** identifies generated translations, **Edited** marks manual changes, and **Reviewed** records approval. When the original changes, **Needs Update** helps you find translations to check again.

= Automatic translation with DeepL, Google and AI providers =

Choose from TranslateX, Google Cloud Translation, DeepL, OpenAI, Google Gemini, Anthropic Claude, Kimi, DeepSeek, Mistral AI, Grok and OpenRouter.

Test the connection, set a daily translation limit and choose an optional fallback provider. With supported AI providers, you can also give translation instructions, such as asking the model to keep product names in the original language.

[youtube https://www.youtube.com/watch?v=5IazRrtuqpA]

= Multilingual SEO and language URLs =

* Give each language its own URL, such as `/de/shop/` and `/fr/shop/`.
* Help search engines discover alternate language versions with automatic `hreflang` tags and an `x-default` link to the source language.
* Adjust canonical URLs for translated pages, including those managed by Yoast SEO and Rank Math.
* Translate supported meta descriptions, image alt text and accessibility labels.
* Keep visitors in their chosen language when they follow supported internal links.

= Add a language switcher =

Insert the LocalizePilot Language Switcher block, enable the automatic header switcher or use the `[localizepilot_switcher]` shortcode. Visitors can switch from `/de/shop/` to `/fr/shop/` and stay on the shop page.

For a centered row of language names written in their own languages, use:

`[localizepilot_switcher style="inline" labels="native" alignment="center"]`

= Monitor translation usage and traffic =

LocalizePilot reuses cached translations to reduce repeat requests. Optional first-party analytics show page views, unique visitors and repeat visits. Filter by language, date or URL to see which translated pages people read.

== Installation ==

1. In WordPress, go to Plugins > Add New and search for LocalizePilot, or upload the plugin ZIP using Upload Plugin.
2. Install and activate LocalizePilot.
3. Open LocalizePilot in the admin menu and choose your target languages.
4. Select a translation provider, enter its API key and test the connection.
5. Review the translation rules and daily limit, enable LocalizePilot and save your settings.
6. Open a post or page, create a translation and review it in your editor.
7. Add a language switcher and check the translated page on your site.

Use pretty permalinks for language-prefixed URLs.

== Frequently Asked Questions ==

= Do I need an API key for automatic translation? =

Yes. Enter the key for your chosen provider. LocalizePilot supports both DeepL API Free and DeepL API Pro keys. Each service sets its own prices and quotas. Review the provider details under External services before translating content.

= Can I translate WooCommerce products? =

Yes. With WooCommerce active, include products in your translation settings. LocalizePilot excludes common cart, checkout and account pages from automatic full-page translation.

= Can I import existing translations from WPML or Polylang? =

Yes. The migration tool imports existing translations, including supported Elementor and Bricks pages, without sending them to a translation provider.

= Should I review AI translations before publishing? =

Yes. Check names, prices, technical terms and links. You can correct the translated version without changing the original.

= Why does a translated URL return a 404 error? =

Check that the language is enabled and that your site uses pretty permalinks. Go to Settings > Permalinks and click Save Changes to refresh the WordPress rewrite rules.

= Does LocalizePilot support right-to-left languages? =

Yes. You can configure right-to-left languages such as Arabic. Check your theme and page layouts in each language.

= What happens if my translation provider is unavailable? =

If you configure a fallback provider, LocalizePilot can retry a failed request with that service. If you enable stale-cache fallback, the plugin can also display a previously cached translation while the service is unavailable.

= Will clearing the cache delete my edits? =

No. WordPress stores your saved corrections separately from generated page caches and block editor snapshots.

= Can logged-in visitors see translated pages? =

Yes. LocalizePilot translates eligible pages in memory for logged-in visitors and keeps their personalized HTML out of the shared page cache. It skips the admin bar and excludes password-protected content and non-GET requests from automatic full-page translation.

= How are unique visitors counted? =

With analytics enabled, each visitor identifier counts once per page and language combination. Page views include repeat visits. See Privacy and data removal for cookie and storage details.

== Screenshots ==

1. LocalizePilot dashboard and translation provider settings.
2. Provider selection and API key configuration.
3. Language selection with a preview of translated URLs.
4. Translation rules and review statuses.
5. Editing translated text and images in the WordPress block editor.
6. Language switcher layouts and display options.
7. Cache settings for translated pages and block editor snapshots.
8. Cache history by page, language, provider and file size.
9. Visitor and page view reports by language.
10. Traffic trends filtered by date, language and URL.

== External services ==

LocalizePilot sends translation requests to the provider configured by the site administrator. If you enable a fallback provider, that service may also receive content when the primary request fails. Each provider receives its own configured API key.

Requests can occur when you test a connection, generate or refresh a translation, or load a page that needs translation, including a page viewed by a logged-in visitor. Requests may include titles, excerpts, block text, visible page text, supported attributes, language codes, model settings and custom instructions.

Each provider controls its own billing, retention, model training, quotas, regional availability, terms, and privacy practices. Review the selected provider's policies before sending personal or sensitive content.

= TranslateX =

* Service and documentation: https://translatex.com/api-documentation
* Terms: https://translatex.com/terms
* Privacy: https://translatex.com/privacy-policy

= Google Cloud Translation =

* Documentation: https://cloud.google.com/translate/docs
* Terms: https://cloud.google.com/terms
* Privacy: https://policies.google.com/privacy

= DeepL =

* Documentation: https://developers.deepl.com/docs
* Terms: https://www.deepl.com/en/pro-license
* Privacy: https://www.deepl.com/en/privacy

= OpenAI =

* Documentation: https://platform.openai.com/docs
* Terms and policies: https://openai.com/policies/
* Privacy: https://openai.com/privacy/

= Google Gemini =

* Documentation: https://ai.google.dev/gemini-api/docs
* Terms: https://ai.google.dev/gemini-api/terms
* Privacy: https://policies.google.com/privacy

= Anthropic Claude =

* Documentation: https://platform.claude.com/docs
* Terms: https://www.anthropic.com/legal/commercial-terms
* Privacy: https://www.anthropic.com/legal/privacy

= Kimi by Moonshot AI =

* Documentation: https://platform.kimi.ai/docs/api/overview
* Terms: https://platform.kimi.ai/docs/agreement/modeluse
* Privacy: https://platform.kimi.ai/docs/agreement/userprivacy

= DeepSeek =

* Documentation: https://api-docs.deepseek.com/
* Terms: https://cdn.deepseek.com/policies/en-UK/deepseek-open-platform-terms-of-service.html
* Privacy and general terms: https://cdn.deepseek.com/policies/en-US/deepseek-terms-of-use.html

= Mistral AI =

* Documentation: https://docs.mistral.ai/
* Terms: https://legal.mistral.ai/terms/commercial-terms-of-service
* Privacy: https://legal.mistral.ai/terms/privacy-policy

= Grok =

* Documentation: https://console.groq.com/docs
* Terms: https://console.groq.com/docs/legal/services-agreement
* Privacy and legal policies: https://console.groq.com/docs/legal

= OpenRouter =

* Documentation: https://openrouter.ai/docs
* Terms: https://openrouter.ai/terms
* Privacy: https://openrouter.ai/privacy/

== Privacy and data removal ==

LocalizePilot stores settings and API keys in the WordPress options table, translation records in the WordPress posts and post-meta tables, daily usage counters in the options table, generated cache files under `wp-content/cache/localizepilot/`, and optional first-party analytics events in a dedicated WordPress database table.

When analytics is enabled, anonymous visitors receive a random `localizepilot_visitor_id` cookie. The plugin stores a one-way hash of that identifier, the normalized source page URL, language code, and visit time. Raw IP addresses and user-agent strings are not stored. The same visitor is counted once per language page in unique visitor reports, while every repeat visit remains available as a page-view event.

Using WordPress's Delete action for the plugin runs `uninstall.php` and removes LocalizePilot settings, usage counters, translation records, analytics events, the analytics table, scheduled cleanup, and generated cache files. Deactivation alone does not delete data.

== Changelog ==

= 1.0.7 =
* Added DeepL as a translation provider, alongside TranslateX, Google Translation, and the AI providers.
* The Providers screen now includes a DeepL card with its own API key field. Free and paid DeepL accounts are both supported and detected automatically from the key.

= 1.0.6 =
* Added translation for pages built with Elementor. A translated Elementor page now keeps its own copy of the layout, so visitors see the page in their language instead of the original.
* Added the same for Bricks.
* Each language can be opened and edited in the page builder itself, from an "Edit with Elementor" button beside the usual editor link on the source page.
* Headings, text, buttons, captions, image alt text and repeated items such as accordions and icon lists are translated. Colours, widths, CSS classes, icon names, links and shortcodes are left exactly as they were.
* Rich text keeps its formatting: bold, links and lists survive translation instead of coming back as plain text.
* Fixed a translated builder page being served the original language from the builder's own rendered-page cache. Each language is now cached separately.
* Migrating from WPML or Polylang now brings builder pages across as well, without sending anything to a translation provider.
* Added the `localizepilot_builders` and `localizepilot_builder_text_keys` filters so another page builder, or a widget from another plugin, can be supported in a few lines.
* Added `localizepilot_console_icon_roots` and `localizepilot_console_groups` so an add-on can give a console screen its own sidebar icon and section.

= 1.0.5 =
* Added migration from WPML and Polylang. A new Migration screen brings existing translations into LocalizePilot — title, content, excerpt, address, featured image and status — and works even after the old plugin has been switched off.
* The migration previews what it will do first, can turn on the languages being brought over, never replaces an existing LocalizePilot translation, and never calls a translation provider. Running it again is safe.
* Added an option to move the old plugin's translated pages to draft after migrating, with one click to put them back.
* Added a Translatable content setting to choose which content types can be translated. By default: posts, pages and WooCommerce products.
* Added a Default language setting. Changing it on a site that already has translations asks for confirmation first.
* Fixed WooCommerce products being only partly supported: deleting a product now removes its translations, editing a product marks its translations as needing an update, and translated product pages are refreshed in the cache after edits.
* Fixed the default language being reset to English whenever settings were saved.
* Fixed English not being selectable as a translation language on sites with another default language.
* Renamed the translation records screen to Translation Pages.

= 1.0.4 =
* Replaced the tabbed settings page with a single-page admin console covering Overview, Translations, Languages, Media, SEO & URLs, Analytics, Performance, Providers, Cache Management, Language Switcher, Settings, and License.
* Added client-side navigation between console screens, a searchable command palette, keyboard shortcuts, and right-to-left layout support throughout the console.
* Added WooCommerce product translation. Products can be translated, edited per language, and served on language-prefixed URLs alongside posts and pages.
* Added country flags beside each language in the frontend language switcher.
* Added language and translation-status filters to the Media screen.
* Added a Performance screen describing what translation monitoring measures, and a License screen for activating a LocalizePilot Pro license.
* Added an add-on API so LocalizePilot Pro can extend the console. An add-on built for a newer API is refused with an explanation instead of failing at runtime.
* Added the `localizepilot_page_processed`, `localizepilot_cache_lookup`, and `localizepilot_provider_request` actions so add-ons can measure translation, cache, and provider timings.
* Improved accessibility: every control that is not connected yet now explains why to screen readers, rather than relying on a tooltip alone.
* Fixed queued cache-warming jobs being left behind on deactivation and uninstall.

= 1.0.3 =
* Added the LocalizePilot brand icon to the admin menu, replacing the generic dashicon.
* Fixed rendered-page warming from logged-in translation workflows without caching personalized WordPress HTML or repeating provider requests for unchanged strings.

= 1.0.2 =
* Fixed the cache system not updating on SiteGround: LocalizePilot now automatically purges SiteGround's Dynamic Cache (SG Optimizer / SuperCacher) whenever the LocalizePilot cache is cleared, a translation is regenerated, a source page is edited, or cache-affecting settings change.
* Added the same automatic purge for LiteSpeed Cache, WP Super Cache, W3 Total Cache, WP Rocket, and WP Engine's page cache.
* Added a "Purge host page cache" button and a detected-cache notice on the Cache tab so the host cache can also be purged manually.
* Added the `localizepilot_purge_external_caches` action so other caching integrations can hook into LocalizePilot's cache-clear events.

= 1.0.1 =
* Added a new Analytics tab with visitor and page-view reports for each language page.
* Added language, date-range, and specific URL filters.
* Added a built-in visitor and page-view graph without external chart libraries.
* Added unique visitor counts to the cache history table.
* Stored repeat visits as separate events while counting each visitor once per language page.
* Added configurable analytics retention and complete analytics-data removal.
* Excluded WordPress `/embed/` endpoints from translation, cache, and analytics processing.
* Removed trailing `/embed/` from URLs displayed in cache and analytics reports.
* Kept translated links on the selected language and translated normal frontend pages for logged-in and logged-out visitors.
* Kept shared rendered-page caching disabled for logged-in and personalized responses.

= 1.0.0 =
* Initial WordPress.org release.
* Added Gutenberg-editable translation records and review statuses.
* Added language-specific media support.
* Added translation and AI provider integrations with optional fallback.
* Added the shortcode and dynamic Gutenberg language switcher block.
* Added same-page language URLs, RTL, canonical, and hreflang support.
* Added persistent content snapshots, rendered-page caching, cache history, and pagination.
