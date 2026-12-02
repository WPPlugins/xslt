=== Better RSS Feeds ===
Contributors: Waterloo Plugins
Tags: rss, feed, rss feed
Requires at least: 4.0.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 2.1.0

Better RSS Feeds improves the appearance of your RSS feeds. 

== Description ==

You can improve the default WordPress RSS feed to include:

- This plugin will add post thumbnail to RSS feed as "media:content" and "enclosure" tags.
- Image is also added to HTML part of "description" and "content:encoded" tags.

= Post thumbnail =
Add post thumnail to each post's excerpt and full text (if enabled in WordPress configuration).
Image will be added just before text of each post in RSS feed.
Post thumbnail is also added as media:content and enclosure tag to RSS feed.

= Full-text RSS Feed when accessed via special URL =
You can access RSS Feed with full content posts even when WordPress is set to RSS "Excerpt only" mode.

== Installation ==

1. Upload to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPress
3. Feed is now updated, you should check it

No more settings are needed.

== Screenshots ==

1. Plugin settings

== Changelog ==
= 2.1.0 =
- Fixed fatal error when uninstalling on PHP 8
- Fixed PHP warnings in feeds
- Fixed image MIME types and escaping in feed output
- Feed styling is skipped when its stylesheet is missing, instead of breaking the feed
- Removed the footer link shown to search engine crawlers

= 2.0.1 =
- Updated feed styles

= 2.0.0 =
- Fixed fatal error

= 1.0.0 =
- Initial
