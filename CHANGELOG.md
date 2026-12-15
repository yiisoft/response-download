# Yii PSR-7 Download Response Factory Change Log

## 1.2.1 under development

- no changes in this release.

## 1.2.0 December 15, 2026

- New #2: Add range request support (@samdark)
- Chg #43: Replace Psalm with PHPStan (@dyaskur, @vjik)
- Enh #38: Explicitly import functions and constants in "use" section (@vjik)
- Enh #43: Narrow `ByteRangeStream::getSize()` return type from `int|null` to `int` (@dyaskur)
- Enh #44: Add PHP 8.6 support (@dyaskur)

## 1.1.0 April 09, 2026

- Enh #16: Add support for `psr/http-message` version `^2.0` (@vjik)
- Enh #28: Try to determine content MIME type automatically (@Mister-42)

## 1.0.0 March 14, 2023

- Initial release.
