# Changelog

## 0.1.3

### Changed
- Tested with Shopclass 7.2.

## 0.1.2

### Changed
- Admin pages are under Plugins → Analytics.

## 0.1.1

### Changed
- README and description say shop events need ShopClass 7.1.

## 0.1.0

### New
- Google Analytics 4 and Meta Pixel from an id on the settings page; with no id nothing is added to any page.
- Shop events from the theme (`aisleTrack`) sent to GA4 and, where Meta has a match, to the pixel.
- Built-in consent bar, on by default: no tag loads before Accept, Decline is remembered for 180 days.
- Ids checked on save; admin, API and preview pages never get a tag.
- Pages whose address carries a reset code, listing secret or mail token never get a tag, and the page address sent to GA4 drops those values.
