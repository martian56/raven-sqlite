# Changelog

## 0.11.0 - 2026-12-19

- Built and tested with Raven 3.19.0. No code changes were needed.

## 0.10.0 - 2026-12-18

- Built and tested with Raven 3.16.0. No code changes were needed.

## 0.9.0 - 2026-12-16

- Built and tested with Raven 3.15.0. No code changes were needed.

## 0.8.0 - 2026-12-16

- Built and tested with Raven 3.14.0. No code changes were needed: the driver binds and reads values through the SQLite C API and does no character classification or trimming.

## 0.7.0 - 2026-12-15

- Built and tested with Raven 3.13.0. No code changes were needed.

## 0.6.0 - 2026-12-15

- Built and tested with Raven 3.12.0. No code changes were needed.

## 0.5.0 - 2026-12-14

- Built and tested with Raven 3.11.0; requires Raven 3.11.0 or newer.
- Text parameters pass their UTF-8 byte length to SQLite, so non-ASCII text binds whole now that `length` counts characters.

## 0.4.0 - 2026-12-06

- Built and tested with Raven 3.9.0; requires Raven 3.9.0 or newer.

## 0.3.0 - 2026-11-21

- Ported to Raven 3 syntax; requires Raven 3.0.1 or newer.

## 0.2.0 - 2026-07-15

- Add checked statement binding, stepping, reading, reset, and finalization APIs.
- Preserve detailed SQLite errors when opening a database or executing a statement.
- Add busy-timeout configuration and checked connection shutdown.
- Preserve embedded NUL bytes in bound and returned text values.
- Expose parameter counts and result column names.
- Expand lifecycle, transaction, error-boundary, and large-value test coverage.
- Test the binding on both Linux and Windows in CI.

## 0.1.0 - 2026-06-29

- Initial release.
