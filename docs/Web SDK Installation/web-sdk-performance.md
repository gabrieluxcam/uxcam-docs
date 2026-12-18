---
title: Web SDK Performance & Data Usage
excerpt: >-
  How the UXCam Web SDK loads, records and uploads data, and what it costs your
  website in load time, CPU, memory and network
deprecated: false
hidden: false
metadata:
  title: UXCam's Web SDK Performance & Data Usage
  description: >-
    How the UXCam Web SDK loads, records and uploads data, and what it costs
    your website in load time, CPU, memory and network
  robots: index
---
# Web SDK Performance & Data Usage

This page explains how the UXCam Web SDK loads, records and uploads data, and what it costs your website in load time, CPU, memory and network. The numbers come from our own lab tests of Web SDK version 2.0.1.

<Callout icon="📘" theme="info">
  ### **In short**

  * No measurable change to CLS, INP or Total Blocking Time
  * On a slow mobile network, LCP can be about 0.1 s later while the SDK downloads. No change on a fast connection.
  * 62.7 KB on the first visit, cached after that
  * About 12 KB uploaded per minute on a typical page
  * About 1 MB of extra memory
</Callout>

## How the SDK Loads

* The snippet loads the SDK asynchronously, so it doesn't block your page from rendering.
* The SDK is 62.7 KB (compressed), split into 9 small files. Browsers cache them, so repeat visits download nothing.
* Before recording, the SDK checks with UXCam that the session can start. If UXCam doesn't answer within 10 seconds, no session is recorded and your page carries on as normal.

| File                                            | Size (compressed) |
| :---------------------------------------------- | :---------------- |
| `index.js` (entry file)                         | 19.9 KB           |
| DomCollector (records the page)                 | 31.8 KB           |
| 7 small files (upload, verification, polyfills) | \~11 KB           |
| **Total**                                       | **62.7 KB**       |

Flutter Web apps download one more file of 18.8 KB. Other websites never download it.

## How Recording Works

1. **First snapshot.** Once UXCam approves the session, the SDK takes one snapshot of the page and uploads it right away. This is the largest single piece of work the SDK does. See [Large Pages](#large-pages-first-snapshot).
2. **Changes.** After that, the SDK records only what changes on the page and how the visitor interacts with it. Masked content is hidden in the browser, so it never reaches UXCam. ➜ [Occlusion - Hide Sensitive Data](https://developer.uxcam.com/docs/occlusion-hide-sensitive-data)
3. **Compression.** Recorded data is gzip-compressed in the browser.
4. **Upload.** Data is uploaded over HTTPS in chunks, every 30 seconds or every 384 KB, whichever comes first. UXCam can change both values for your app. You can't change them from the dashboard, so reach out to [team@uxcam.com](mailto:team@uxcam.com). WebSocket is used only as a fallback. Over WebSocket, data streams continuously instead of in chunks.

Recording runs on the page's main thread. Flutter Web works differently. See [Flutter Web](#flutter-web).

## Test Setup

| Setting     | Value                                               |
| :---------- | :-------------------------------------------------- |
| Browser     | Chrome 153                                          |
| CPU         | Slowed down 4x (Lighthouse's default for mobile)    |
| Network     | Slow 4G: 1.5 Mbps down, 0.7 Mbps up, 560 ms latency |
| Test page   | A product listing page built for the test. For page load: a stylesheet, a 168 KB hero image and an app script |
| SDK version | 2.0.1                                               |
| Date        | December 2026                                       |

## Page Load

Median of 30 cold page loads each, with the snippet before `</head>` as in the install guide. The hero image is the Largest Contentful Paint element.

| Metric                   | Without UXCam | With UXCam | Difference          |
| :----------------------- | :------------ | :--------- | :------------------ |
| First Contentful Paint   | 1,900 ms      | 1,906 ms   | No measurable change |
| Largest Contentful Paint | 3,212 ms      | 3,312 ms   | +100 ms (+3%)       |
| Cumulative Layout Shift  | 0             | 0          | None                |
| Total Blocking Time      | 15 ms         | 15 ms      | None                |
| `load` event             | 3,208 ms      | 3,313 ms   | +105 ms             |

* **Why LCP moves.** The SDK's entry file (19.9 KB) downloads at the same time as the hero image, so on slow 4G the image finishes about 0.1 s later. The SDK doesn't block rendering or the main thread.
* **When it doesn't move.** If your LCP element is text, or finishes loading before the SDK file arrives, LCP doesn't change. On a fast connection, we measured no meaningful change to LCP (about 4 ms, within run-to-run variation) and the `load` event fired about 0.08 s later.
* **What counts as a real change.** Loading the same page twice without the SDK gave results within ±4 ms of each other. Differences that small are run-to-run variation.

## During a Session

60-second sessions, 8 runs per page type.

|                            | Typical page         | Busy page            |
| :------------------------- | :------------------- | :------------------- |
| SDK CPU time per minute    | 84 ms (0.14%)        | 224 ms (0.37%)       |
| Range across runs          | 70–197 ms            | 150–398 ms           |
| Interaction to Next Paint  | No measurable change | No measurable change |
| Upload at session start    | 9.4 KB               | 9.4 KB               |
| Upload per minute          | 12.2 KB              | 36.7 KB              |
| Upload requests per minute | 2                    | 2                    |
| Extra memory               | 1.0 MB               | 1.0 MB               |

A ten-minute visit on a typical page uploads about 130 KB in total, spread over 20 short requests.

## Large Pages (First Snapshot)

The first snapshot happens once per page load, after the page is on screen. Its cost grows with the number of elements on the page. Median of 6 runs.

| Elements on the page | SDK work | Page frozen | Upload |
| :------------------- | :------- | :---------- | :----- |
| 1,000                | 85 ms    | 8 ms        | 14 KB  |
| 10,000               | 182 ms   | 112 ms      | 74 KB  |
| 50,000               | 661 ms   | 644 ms      | 339 KB |

"Page frozen" is the part of the work long enough for a visitor to possibly notice. Most pages have a few hundred to a few thousand elements. Long tables, feeds and dashboards can reach tens of thousands.

<Callout icon="🚧" theme="warn">
  ### **Pages with tens of thousands of elements**

  Browsers treat any task over 50 ms as a long task, and a click that lands during one can feel slow. To see how many elements a page has, run `document.querySelectorAll('*').length` in the browser console.
</Callout>

## Large Changes to the Page

SDK CPU time for one large change, median of 6 runs.

| Change                         | SDK CPU time |
| :----------------------------- | :----------- |
| Change 10,000 attributes       | 52 ms        |
| Add 10,000 elements            | 101 ms       |
| Build a tree 1,000 levels deep | 118 ms       |
| Add, then move 10,000 elements | 193 ms       |
| Add, remove, then add again    | 265 ms       |
| Add deeply nested lists        | 590 ms       |

Each change uploads under 100 KB. In 4 of the 6 tests, the screen updated as fast as without the SDK. Changing 10,000 attributes added 31 ms, and building the deep tree added 8 ms.

## When Something Goes Wrong

| Situation                                    | What happens                                                                                                                                                                                                             |
| :------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| An ad blocker blocks the SDK                 | The SDK never downloads. Your website works as usual, and the visit isn't recorded.                                                                                                                                      |
| UXCam doesn't answer when the session starts | The SDK waits 10 seconds, then stops. No session is recorded.                                                                                                                                                            |
| An upload fails                              | The SDK keeps the recorded data in memory and tries again, waiting up to about 4 minutes between tries. If the connection is back within about 7 minutes of the last successful upload, the data joins the same session. |
| The connection is down for longer            | The session ends at the last successful upload, and the data recorded offline is dropped. The visitor's next interaction starts a new session.                                                                           |
| The tab is closed while offline              | Data that wasn't uploaded yet is lost, because it's held in memory.                                                                                                                                                      |
| The WebSocket connection drops               | There's no offline buffer on WebSocket, so the session ends. UXCam keeps what it already received, and the visitor's next interaction starts a new session.                                                              |
| An error happens inside the SDK              | The SDK catches it. Your page never sees it.                                                                                                                                                                             |

## Flutter Web

Flutter Web draws on a canvas, so the SDK records pictures of the canvas instead of page changes.

* Up to 3 pictures per second. Pictures that haven't changed are dropped.
* Pictures are encoded as WebP in a web worker and sent in batches every 3 seconds.
* Recording is turned on through the Flutter UXCam SDK. ➜ [Flutter Web](https://developer.uxcam.com/docs/flutter-web)

The test results on this page don't cover Flutter Web.

## Test Limits

* Timings were measured in Chrome only. Safari and Firefox were checked for recording, not for timings.
* The test page is a lab page. How much your website uploads depends on its content.
* Flutter Web isn't covered.

## Related

* [Configure Content Security Policy (CSP)](https://developer.uxcam.com/docs/configure-content-security-policy-csp)
* [Occlusion - Hide Sensitive Data](https://developer.uxcam.com/docs/occlusion-hide-sensitive-data)
* [Does the UXCam Web SDK slow down your website? We measured it (2026)](https://uxcam.com/blog/web-sdk-performance/)

## Support

For questions or support, reach out to us at [team@uxcam.com](mailto:team@uxcam.com).