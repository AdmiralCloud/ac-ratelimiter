## [3.0.4](https://github.com/admiralcloud/ac-ratelimiter/compare/v3.0.3..v3.0.4) (2026-12-31 11:37:47)


### Chores


* **App:** Updated packages | MP | [aa475263ec901f6b26a09983aef2aafc161be997](https://github.com/admiralcloud/ac-ratelimiter/commit/aa475263ec901f6b26a09983aef2aafc161be997)    
Updated packages  
Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
## [3.0.3](https://github.com/admiralcloud/ac-ratelimiter/compare/v3.0.2..v3.0.3) (2026-11-29 15:17:44)


### Chores


* **App:** Updated packages | MP | [63d7e30cd53426b42d6b07451dcc84adcfd767e7](https://github.com/admiralcloud/ac-ratelimiter/commit/63d7e30cd53426b42d6b07451dcc84adcfd767e7)    
Updated packages  
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
### Chores


* **App:** Removed test exit code fallback | MP | [2e953db40256d07c5bcb5d7fcb6231d049551c37](https://github.com/admiralcloud/ac-ratelimiter/commit/2e953db40256d07c5bcb5d7fcb6231d049551c37)    
Removed the || : fallback from the test script so failing tests make yarn test fail.  
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
## [3.0.2](https://github.com/admiralcloud/ac-ratelimiter/compare/v3.0.1..v3.0.2) (2026-11-29 14:22:50)


### Chores


* **App:** Updated packages | MP | [e56ea7ad5ba99a34531c03c7785ec68104ca0c07](https://github.com/admiralcloud/ac-ratelimiter/commit/e56ea7ad5ba99a34531c03c7785ec68104ca0c07)    
Updated packages  
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
## [3.0.1](https://github.com/admiralcloud/ac-ratelimiter/compare/v3.0.0..v3.0.1) (2026-10-16 15:27:53)


### Bug Fix


* **App:** Package updates | MP | [b0ae559793bcafae0b5c47e909116e0b0674daf0](https://github.com/admiralcloud/ac-ratelimiter/commit/b0ae559793bcafae0b5c47e909116e0b0674daf0)    
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
# [3.0.0](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.24..v3.0.0) (2026-10-08 14:38:06)


### Bug Fix


* **Limiter:** Fixed rejection handling for high waiting list | MP | [fc96475f5eafaab411a4ea114ccfe7992b8d4500](https://github.com/admiralcloud/ac-ratelimiter/commit/fc96475f5eafaab411a4ea114ccfe7992b8d4500)    
Improve error message, when maxWaiting for throttle limit hits, allow route settings without any throttle limit  
Related issues:
## BREAKING CHANGES
* **Limiter:** New error message tooManyConcurrentRequest, Route configs without throttleLimit lose the implicit throttling.
## [2.0.24](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.23..v2.0.24) (2026-10-06 16:35:00)


### Bug Fix


* **Limiter:** Fix Redis key without TTL for limit <= 1, improved test | MP | [5eea477ded91b958d9591a9a6230458e30afaac9](https://github.com/admiralcloud/ac-ratelimiter/commit/5eea477ded91b958d9591a9a6230458e30afaac9)    
Fix Redis key without TTL for limit <= 1 and improved test coverage  
Related issues:
### Chores


* **Misc:** Updated packages | MP | [522dca5430c69f80f3907bc2703bf8b7d45eed00](https://github.com/admiralcloud/ac-ratelimiter/commit/522dca5430c69f80f3907bc2703bf8b7d45eed00)    
Updated packages  
Related issues:
## [2.0.23](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.22..v2.0.23) (2026-10-01 17:18:05)


### Bug Fix


* **Limiter:** Rate limiter never resets under sustained low-rate traffic | MP | [7cf346c6c913efb8ab467b7f8c0638268f141835](https://github.com/admiralcloud/ac-ratelimiter/commit/7cf346c6c913efb8ab467b7f8c0638268f141835)    
Rate limiter never resets under sustained low-rate traffic when using Node Cache  
Related issues:
### Chores


* **Misc:** Updated packages | MP | [e0be801455231d736eaa9f1179554e509dbfce87](https://github.com/admiralcloud/ac-ratelimiter/commit/e0be801455231d736eaa9f1179554e509dbfce87)    
Updated packages  
Related issues:
## [2.0.22](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.21..v2.0.22) (2026-08-24 08:36:46)


### Bug Fix


* **Limiter:** Redis rate limiter counter never resets due to wrong key in expire call | MP | [a3f4e16fd4f68887e532d6e0270e374484e36b3d](https://github.com/admiralcloud/ac-ratelimiter/commit/a3f4e16fd4f68887e532d6e0270e374484e36b3d)    
Redis rate limiter counter never resets due to wrong key in expire call  
Related issues:
## [2.0.21](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.20..v2.0.21) (2026-08-23 11:18:23)


### Bug Fix


* **App:** Package updates | MP | [52594dd9966333a2456dae62da1c687237052148](https://github.com/admiralcloud/ac-ratelimiter/commit/52594dd9966333a2456dae62da1c687237052148)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.20](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.19..v2.0.20) (2026-08-01 13:59:24)


### Bug Fix


* **App:** Package updates | MP | [7b206792f6bd9fd103f8144bee59fd72db509136](https://github.com/admiralcloud/ac-ratelimiter/commit/7b206792f6bd9fd103f8144bee59fd72db509136)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.19](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.18..v2.0.19) (2026-07-12 07:29:44)


### Bug Fix


* **App:** Package updates | MP | [e799bc744283565cf7768a3397429b370ae24a46](https://github.com/admiralcloud/ac-ratelimiter/commit/e799bc744283565cf7768a3397429b370ae24a46)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.18](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.17..v2.0.18) (2026-06-22 15:08:39)


### Bug Fix


* **App:** Package updates | MP | [40f3a9b34f4a53f3aed7030dd9f0a52ca40e7058](https://github.com/admiralcloud/ac-ratelimiter/commit/40f3a9b34f4a53f3aed7030dd9f0a52ca40e7058)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.17](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.16..v2.0.17) (2026-06-22 14:48:31)


### Bug Fix


* **Limiter:** Prevent connection accumulation | MP | [81f1f4834f452ce40034f8551eaa74bd78ff45b7](https://github.com/admiralcloud/ac-ratelimiter/commit/81f1f4834f452ce40034f8551eaa74bd78ff45b7)    
Removed final throttling. Added cap for waiting requests  
Related issues:
* **Limiter:** Package updates | MP | [c4b41c654b3367f9cfb27916e2ec0e4458bd546e](https://github.com/admiralcloud/ac-ratelimiter/commit/c4b41c654b3367f9cfb27916e2ec0e4458bd546e)    
Package updates  
Related issues:
### Tests


* **Limiter:** Improved tests | MP | [9354bbb34c8db60d8b4fef666d9ee591f2671d95](https://github.com/admiralcloud/ac-ratelimiter/commit/9354bbb34c8db60d8b4fef666d9ee591f2671d95)    
Tighten waiting cap assertion to exact count  
Related issues:
## [2.0.16](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.15..v2.0.16) (2026-05-24 05:45:17)


### Bug Fix


* **App:** Package updates | MP | [74400761ba0910f03486520bc60f7fc39d8807ed](https://github.com/admiralcloud/ac-ratelimiter/commit/74400761ba0910f03486520bc60f7fc39d8807ed)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.15](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.14..v2.0.15) (2026-05-18 19:34:11)


### Bug Fix


* **App:** Package updates | MP | [f9991dd527dd5040fcd6f8cd0dd586ac07b70a42](https://github.com/admiralcloud/ac-ratelimiter/commit/f9991dd527dd5040fcd6f8cd0dd586ac07b70a42)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.14](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.13..v2.0.14) (2026-05-04 11:45:28)


### Bug Fix


* **Limiter:** Package updates | MP | [f6db5788977e44d364dba75954aa775e353b0bec](https://github.com/admiralcloud/ac-ratelimiter/commit/f6db5788977e44d364dba75954aa775e353b0bec)    
Package updates and added license info (MIT)  
Related issues:
## [2.0.13](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.12..v2.0.13) (2026-04-24 19:05:35)


### Bug Fix


* **App:** Package updates | MP | [70df89202420d6a1328c2733c6ff7bad02c6057d](https://github.com/admiralcloud/ac-ratelimiter/commit/70df89202420d6a1328c2733c6ff7bad02c6057d)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.12](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.11..v2.0.12) (2026-04-17 07:54:55)


### Bug Fix


* **App:** Package updates | MP | [bf6f18154fb3cbca8ca7dc84e4980ee5e94e8fed](https://github.com/admiralcloud/ac-ratelimiter/commit/bf6f18154fb3cbca8ca7dc84e4980ee5e94e8fed)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [2.0.11](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.10..v2.0.11) (2026-04-04 11:18:56)


### Bug Fix


* **Misc:** Package updates | MP | [d9cbcf8b769b01326426c692cc3a131a22538170](https://github.com/admiralcloud/ac-ratelimiter/commit/d9cbcf8b769b01326426c692cc3a131a22538170)    
Package updates  
Related issues:

## [2.0.10](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.9..v2.0.10) (2026-03-21 13:02:11)


### Bug Fix

* **Limiter:** Package updates | MP | [570df2068a1ec32ca4aed78d9f4746997e4f1631](https://github.com/admiralcloud/ac-ratelimiter/commit/570df2068a1ec32ca4aed78d9f4746997e4f1631)    
Package updates  
Related issues:

## [2.0.9](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.8..v2.0.9) (2026-02-28 12:16:07)


### Bug Fix

* **Misc:** Package updates | MP | [48a5f4869cec8231b18b6dd9891fe8e4f7b8e5dc](https://github.com/admiralcloud/ac-ratelimiter/commit/48a5f4869cec8231b18b6dd9891fe8e4f7b8e5dc)    
Package updates  
Related issues:

## [2.0.8](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.7..v2.0.8) (2026-02-24 18:53:30)


### Bug Fix

* **Misc:** Package updates | MP | [2c1f50da711acab29e7e5c18c19a3be427c33100](https://github.com/admiralcloud/ac-ratelimiter/commit/2c1f50da711acab29e7e5c18c19a3be427c33100)    
Package updates incl ESLint 9 -> 10 and lint fixes  
Related issues:

## [2.0.7](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.6..v2.0.7) (2026-02-03 08:30:54)


### Bug Fix

* **Limiter:** Package updates | MP | [a4259bd5791eacaf62347bdb24029b67aa956647](https://github.com/admiralcloud/ac-ratelimiter/commit/a4259bd5791eacaf62347bdb24029b67aa956647)    
Package updates  
Related issues:

## [2.0.6](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.5..v2.0.6) (2025-09-19 05:24:50)


### Bug Fix

* **Misc:** Package updates | MP | [bbfa1755288e1e3b93ed53e7a4df28c184a092ac](https://github.com/admiralcloud/ac-ratelimiter/commit/bbfa1755288e1e3b93ed53e7a4df28c184a092ac)    
Package updates  
Related issues:

## [2.0.5](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.4..v2.0.5) (2025-08-30 07:15:32)


### Bug Fix

* **Limiter:** Package update | MP | [6bc7847c780c2e9b32db9cdc0ec5aa0f111eea1f](https://github.com/admiralcloud/ac-ratelimiter/commit/6bc7847c780c2e9b32db9cdc0ec5aa0f111eea1f)    
Package updates  
Related issues:

## [2.0.4](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.3..v2.0.4) (2025-03-18 08:58:07)


### Bug Fix

* **Limiter:** Package updates | MP | [60e4a95e0e836f6bbf992b719ab9a43d0522dd77](https://github.com/admiralcloud/ac-ratelimiter/commit/60e4a95e0e836f6bbf992b719ab9a43d0522dd77)    
Package updates  
Related issues:
<a name="2.0.3"></a>

## [2.0.3](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.2..v2.0.3) (2024-07-06 19:12:47)


### Bug Fix

* **Limiter:** Package updates | MP | [a04fe1e659ea2a44b9dd70716e6c05c1da1b4a20](https://github.com/admiralcloud/ac-ratelimiter/commit/a04fe1e659ea2a44b9dd70716e6c05c1da1b4a20)    
Package updates  
Related issues: [undefined/undefined#master](undefined/browse/master)
<a name="2.0.2"></a>

## [2.0.2](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.1..v2.0.2) (2024-07-06 18:51:38)


### Bug Fix

* **Limiter:** Replaced isPrivateIP with isSpecialIP | MP | [d14140a22a00e5a18eb21d286712f21f8daea8f3](https://github.com/admiralcloud/ac-ratelimiter/commit/d14140a22a00e5a18eb21d286712f21f8daea8f3)    
Replaced isPrivateIP with isSpecialIP  
Related issues: [undefined/undefined#master](undefined/browse/master)
<a name="2.0.1"></a>

## [2.0.1](https://github.com/admiralcloud/ac-ratelimiter/compare/v2.0.0..v2.0.1) (2024-07-06 14:32:00)


### Bug Fix

* **Limiter:** Updated packages | MP | [6d31ce52d1b300021ba471c3a6261859604ceec5](https://github.com/admiralcloud/ac-ratelimiter/commit/6d31ce52d1b300021ba471c3a6261859604ceec5)    
Updated packages. Use ACError package. Fixed tests for updated packages  
Related issues: [undefined/undefined#develop](undefined/browse/develop)
<a name="2.0.0"></a>
 
# [2.0.0](https://github.com/admiralcloud/ac-ratelimiter/compare/v1.0.10..v2.0.0) (2024-02-26 07:51:24)


### Feature

* **Limiter:** Add function to return which storage is used | MP | [cad5a69e1265b8ed44f1146a2dddc65777ba94da](https://github.com/admiralcloud/ac-ratelimiter/commit/cad5a69e1265b8ed44f1146a2dddc65777ba94da)    
Add function to return which storage is used  
Related issues: [undefined/undefined#develop](undefined/browse/develop)
* **Limiter:** Complete re-write as class | MP | [951f21582833e06fccc90ee65edf6eadd30c4d24](https://github.com/admiralcloud/ac-ratelimiter/commit/951f21582833e06fccc90ee65edf6eadd30c4d24)    
Ratelimiter is now a class and works out-of-the-box without Redis  
Related issues: [undefined/undefined#develop](undefined/browse/develop)
### Bug Fix

* **Limiter:** Package updates | MP | [05828c26cdd56dde87258267d014c0019532647e](https://github.com/admiralcloud/ac-ratelimiter/commit/05828c26cdd56dde87258267d014c0019532647e)    
Package updates  
Related issues: [undefined/undefined#develop](undefined/browse/develop)
### Chores

* **Limiter:** Make this version 2.0.0-beta.1 | MP | [8b1361c91332180ad3f2c6b14bf33f3330048400](https://github.com/admiralcloud/ac-ratelimiter/commit/8b1361c91332180ad3f2c6b14bf33f3330048400)    
Make this version 2.0.0-beta.1  
Related issues: [undefined/undefined#develop](undefined/browse/develop)
## BREAKING CHANGES
* **Limiter:** Complete re-write as class
<a name="1.0.10"></a>

## [1.0.10](https://github.com/admiralcloud/ac-ratelimiter/compare/v1.0.9..v1.0.10) (2023-01-02 19:44:47)


### Bug Fix

* **Limiter:** Package updates | MP | [e98140d27fd8d7b01d26579a0a3e4c667e0d7765](https://github.com/admiralcloud/ac-ratelimiter/commit/e98140d27fd8d7b01d26579a0a3e4c667e0d7765)    
Package updates  
Related issues: [undefined/undefined#master](undefined/browse/master)
### Tests

* **Limiter:** Replaced expect with chai/expect | MP | [b1edd733c9561c76e2c7c0543a5da8ad5e570511](https://github.com/admiralcloud/ac-ratelimiter/commit/b1edd733c9561c76e2c7c0543a5da8ad5e570511)    
Replaced expect with chai/expect  
Related issues: [undefined/undefined#master](undefined/browse/master)
### Chores

* **Limiter:** Add Github workflows | MP | [ec07c17da774449b535b8b0a34a98adb5735bbe2](https://github.com/admiralcloud/ac-ratelimiter/commit/ec07c17da774449b535b8b0a34a98adb5735bbe2)    
Add Github workflows  
Related issues: [undefined/undefined#master](undefined/browse/master)
### Chores

* **Limiter:** Updated packages | MP | [995e427b7dc291a391ef7be1c6a6593849234000](https://github.com/admiralcloud/ac-ratelimiter/commit/995e427b7dc291a391ef7be1c6a6593849234000)    
Updated packages  
Related issues: [undefined/undefined#master](undefined/browse/master)
<a name="1.0.9"></a>

## [1.0.9](https://github.com/admiralcloud/ac-ratelimiter/compare/v1.0.8..v1.0.9) (2021-10-09 10:32:36)


### Bug Fix

* **Limiter:** Package updates | MP | [8f25561c31f8618d45affac87baa862ca1764c42](https://github.com/admiralcloud/ac-ratelimiter/commit/8f25561c31f8618d45affac87baa862ca1764c42)    
Package updates
### Tests

* **Limiter:** Added test for local IPs | MP | [27c58ecd874d692481594d82cfde91f65909ec91](https://github.com/admiralcloud/ac-ratelimiter/commit/27c58ecd874d692481594d82cfde91f65909ec91)    
Added test for local IPs
<a name="1.0.8"></a>

## [1.0.8](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.7..v1.0.8) (2021-07-13 14:13:17)


### Bug Fix

* **Limiter:** Ignore private IPs per default | MP | [ef2222a12bc5a3da23d1a14c87d2be7dc3f76d3f](https://github.com/mmpro/ac-ratelimiter/commit/ef2222a12bc5a3da23d1a14c87d2be7dc3f76d3f)    
Ignore private IPs per default
### Style

* **Limiter:** Remove console.log | MP | [4c9879e0cf8dba4b761000a077d284c4759c4458](https://github.com/mmpro/ac-ratelimiter/commit/4c9879e0cf8dba4b761000a077d284c4759c4458)    
Remove console.log
### Chores

* **Limiter:** Use yarn 1 | MP | [841574e53c02f9bc996a3c1ec19cbf0651ad94ec](https://github.com/mmpro/ac-ratelimiter/commit/841574e53c02f9bc996a3c1ec19cbf0651ad94ec)    
Use yarn 1
* **Limiter:** Go back to yarn 1 | MP | [f7581c4197b9493468d273b664ed88f81b11e2c4](https://github.com/mmpro/ac-ratelimiter/commit/f7581c4197b9493468d273b664ed88f81b11e2c4)    
Go back to yarn 1
* **Misc:** Prepare repo for yarn2 | MP | [4aa6c6846b41548b6fab897af943ca82b9e71f28](https://github.com/mmpro/ac-ratelimiter/commit/4aa6c6846b41548b6fab897af943ca82b9e71f28)    
Prepare repo for yarn2
<a name="1.0.7"></a>

## [1.0.7](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.6..v1.0.7) (2020-12-07 08:10:58)


### Bug Fix

* **Limiter:** Only use fallback route if not setting is available | MP | [a634585fc263ab2f2829d2bda3a1a27ae98a1d41](https://github.com/mmpro/ac-ratelimiter/commit/a634585fc263ab2f2829d2bda3a1a27ae98a1d41)    
Limiter should check for real routes before using the fallback route.
<a name="1.0.6"></a>

## [1.0.6](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.5..v1.0.6) (2020-12-07 07:13:12)


### Bug Fix

* **Limiter:** Fixed order of rules | MP | [354e1a00e5f90cba767ae7ca62050e6b9f205d73](https://github.com/mmpro/ac-ratelimiter/commit/354e1a00e5f90cba767ae7ca62050e6b9f205d73)    
Make sure to use the proper route/rule if no clientId (or IP) is set.
### Chores

* **Limiter:** Updated packages | MP | [8bd00af42be75976412d3cb4cff1b130ecd85aaa](https://github.com/mmpro/ac-ratelimiter/commit/8bd00af42be75976412d3cb4cff1b130ecd85aaa)    
Updated packages
<a name="1.0.5"></a>

## [1.0.5](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.4..v1.0.5) (2020-12-05 20:14:28)


### Bug Fix

* **Limiter:** For more flexibility it is now possible to bind rate limits to clientId | MP | [d55a1c6dd14473be5c257cc37305da142f684b80](https://github.com/mmpro/ac-ratelimiter/commit/d55a1c6dd14473be5c257cc37305da142f684b80)    
For more flexibility it is now possible to bind rate limits to clientId
<a name="1.0.4"></a>

## [1.0.4](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.3..v1.0.4) (2020-11-23 11:51:25)


### Bug Fix

* **Limiter:** Do not crash if identifier is no string | MP | [64ac4fb525ea2e82c673d20d82f6c97cf3bafa34](https://github.com/mmpro/ac-ratelimiter/commit/64ac4fb525ea2e82c673d20d82f6c97cf3bafa34)    
We now check if identifier is a string before replace operation.
<a name="1.0.3"></a>

## [1.0.3](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.2..v1.0.3) (2020-11-21 20:10:52)


### Bug Fix

* **Limiter:** Do not use rateLimitCounter from request object | MP | [5fa94a5d4baa97882b3fc730a98b74ebd7643f27](https://github.com/mmpro/ac-ratelimiter/commit/5fa94a5d4baa97882b3fc730a98b74ebd7643f27)    
In order to avoid a bug where expire time is not set, we do not use any other increment mechanism. Only ac-ratelimiter should handle rate limiting.
### Chores

* **Limiter:** Updated packages | MP | [7bf0e4037a07403c98cbabfbf041fb1f39ae07b5](https://github.com/mmpro/ac-ratelimiter/commit/7bf0e4037a07403c98cbabfbf041fb1f39ae07b5)    
Updated packages
<a name="1.0.2"></a>

## [1.0.2](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.1..v1.0.2) (2020-11-19 20:10:24)


### Bug Fix

* **Limiter:** Add function to reset rate limiter | MP | [dc8cd18b6c506837f285df103f924131c9ae68b6](https://github.com/mmpro/ac-ratelimiter/commit/dc8cd18b6c506837f285df103f924131c9ae68b6)    
Add function to reset rate limiter
### Documentation

* **Limiter:** Fixed typo in README | MP | [66edb71a0e8fa9ecdb6c6729aa695c0d06f062eb](https://github.com/mmpro/ac-ratelimiter/commit/66edb71a0e8fa9ecdb6c6729aa695c0d06f062eb)    
Fixed typo in README
### Chores

* **Limiter:** Use ac-semantic-release | MP | [f112eda15c8f2c3bc8fe21bd5acc17fe487d3894](https://github.com/mmpro/ac-ratelimiter/commit/f112eda15c8f2c3bc8fe21bd5acc17fe487d3894)    
Use ac-semantic-release
<a name="1.0.1"></a>
## [1.0.1](https://github.com/mmpro/ac-ratelimiter/compare/v1.0.0...v1.0.1) (2019-12-18 18:57)


### Bug Fixes

* **App:** Use generic identifier instead of token/link | MP ([befbb4c2f025352e81178e77eafb109d11540ea4](https://github.com/mmpro/ac-ratelimiter/commit/befbb4c2f025352e81178e77eafb109d11540ea4))    
  Use generic identifier instead of token/link



<a name="1.0.0"></a>
# 1.0.0 (2019-12-18 18:24)


### Bug Fixes

* **App:** Return loginfo with callback | MP ([1ba2eb6a7b7160c1c4ebfab3b57e356dcbcdb20d](https://github.com/mmpro/ac-ratelimiter/commit/1ba2eb6a7b7160c1c4ebfab3b57e356dcbcdb20d))    
  Every Rate limiter call returns a log object which can be used by your app


### Features

* **App:** Initial version | MP ([0bd66b67374c7b3fca7ea414d59e13103c8915f5](https://github.com/mmpro/ac-ratelimiter/commit/0bd66b67374c7b3fca7ea414d59e13103c8915f5))    
  Initial version



