"custom"-type sites rely on custom selector settings. This page contains known-good selectors for such series.

## Pale Lights

* Combined
  ```json
  {"content_selector": "#main .entry-content", "chapter_selector": "#main .entry-content > ul > li > a", "filter_selector": ".sharedaddy, .wpcnt, style"}
  ```

* Book 1
  ```json
  {"content_selector": "#main .entry-content", "chapter_selector": "#main .entry-content > ul:nth-of-type(1) > li > a", "filter_selector": ".sharedaddy, .wpcnt, style"}
  ```

* Book 2
  ```json
  {"content_selector": "#main .entry-content", "chapter_selector": "#main .entry-content > ul:nth-of-type(2) > li > a", "filter_selector": ".sharedaddy, .wpcnt, style"}
  ```

## A Practical Guide to Evil

* Book 1

  ```json
  {"content_selector": "#main .entry-content", "chapter_selector": "#main .entry-content > ul:nth-of-type(1) > li > a", "filter_selector": ".sharedaddy, .wpcnt, style"}
  ```