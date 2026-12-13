# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-13)

<section class="features">

### Features

-   [`4f70a0f`](https://github.com/stdlib-js/stdlib/commit/4f70a0ff835321a572b652c3d4633cb8944e7fd7) - add `stats/base/dists/wald` namespace [(#15861)](https://github.com/stdlib-js/stdlib/pull/15861)
-   [`8fb16e7`](https://github.com/stdlib-js/stdlib/commit/8fb16e7267f1b81c98367d08c83c613bf85e7a8f) - add `stats/base/dists/wald/ctor` [(#15859)](https://github.com/stdlib-js/stdlib/pull/15859)
-   [`df8d0e7`](https://github.com/stdlib-js/stdlib/commit/df8d0e727dd916dc8b74faddab08e11f8ddee3c5) - add `stats/base/dists/wald/quantile` [(#13722)](https://github.com/stdlib-js/stdlib/pull/13722)
-   [`bebe2dc`](https://github.com/stdlib-js/stdlib/commit/bebe2dcc1da7792fde08ff562a766c534950ca49) - add `stats/base/dists/wald/logcdf` [(#13880)](https://github.com/stdlib-js/stdlib/pull/13880)
-   [`47b5192`](https://github.com/stdlib-js/stdlib/commit/47b5192079de3a49f9713d5643dc3b48aa7fc7cf) - add `stats/base/dists/wald/logpdf` [(#13884)](https://github.com/stdlib-js/stdlib/pull/13884)
-   [`30684c6`](https://github.com/stdlib-js/stdlib/commit/30684c67969ef0e85110c985d4dbead7bf5a7e66) - add `stats/base/dists/wald/stdev` [(#13746)](https://github.com/stdlib-js/stdlib/pull/13746)
-   [`f1c6572`](https://github.com/stdlib-js/stdlib/commit/f1c65722a3e378195187b5c815f50cbda36e1e3d) - add `stats/base/dists/wald/mgf` [(#12399)](https://github.com/stdlib-js/stdlib/pull/12399)
-   [`01a27ec`](https://github.com/stdlib-js/stdlib/commit/01a27ec5dc2458180b2632fe68b4ed8892591ee9) - add `stats/base/dists/wald/cdf` [(#9709)](https://github.com/stdlib-js/stdlib/pull/9709)
-   [`4479454`](https://github.com/stdlib-js/stdlib/commit/44794544dd42a8689596d1a6be15d59fa9de328f) - add `stats/base/dists/wald/mode` [(#10205)](https://github.com/stdlib-js/stdlib/pull/10205)
-   [`0f2ea57`](https://github.com/stdlib-js/stdlib/commit/0f2ea572ed30d6c259cb103182a1237ec430b983) - add Wald distribution variance package [(#9730)](https://github.com/stdlib-js/stdlib/pull/9730)
-   [`3088f39`](https://github.com/stdlib-js/stdlib/commit/3088f3987094c907d9b81fbdeeea5ac58a915ac3) - add implementation of `stats/base/dists/wald/kurtosis` [(#10216)](https://github.com/stdlib-js/stdlib/pull/10216)
-   [`96f2808`](https://github.com/stdlib-js/stdlib/commit/96f28086b0a4bf03556f5ba91078d68c1823a27d) - add implementation of `stats/base/dists/wald/skewness` [(#10206)](https://github.com/stdlib-js/stdlib/pull/10206)
-   [`ef0435b`](https://github.com/stdlib-js/stdlib/commit/ef0435b69f05fa6a8d0e7d4ee44c72e1ccff1dd9) - add Wald distribution PDF [(#9324)](https://github.com/stdlib-js/stdlib/pull/9324)
-   [`92d23f5`](https://github.com/stdlib-js/stdlib/commit/92d23f56523bf43782063a7a00b4499502ac1c38) - add Wald distribution mean [(#9502)](https://github.com/stdlib-js/stdlib/pull/9502)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`f51d7fe`](https://github.com/stdlib-js/stdlib/commit/f51d7fed453924f3d346c8591c5542dfa9955c5d) - avoid overflow and duplicate computation [(#14446)](https://github.com/stdlib-js/stdlib/pull/14446)
-   [`76d80cc`](https://github.com/stdlib-js/stdlib/commit/76d80cc4bab398ee4335d7c604171b367882da64) - avoid overflow in `stats/base/dists/wald/logpdf` [(#14412)](https://github.com/stdlib-js/stdlib/pull/14412)

</section>

<!-- /.bug-fixes -->

<section class="issues">

### Closed Issues

This release closes the following issue:

[#209](https://github.com/stdlib-js/stdlib/issues/209)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`d51cce6`](https://github.com/stdlib-js/stdlib/commit/d51cce6f0ee73fe7004f682b3157da502fb43d52) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/variance` [(#17354)](https://github.com/stdlib-js/stdlib/pull/17354) _(by Razeen Shaheed)_
-   [`6c6d786`](https://github.com/stdlib-js/stdlib/commit/6c6d7869a383518533e867ab5dd20f984ce04439) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/stdev` [(#17353)](https://github.com/stdlib-js/stdlib/pull/17353) _(by Razeen Shaheed)_
-   [`c193136`](https://github.com/stdlib-js/stdlib/commit/c19313609ac0245139e00480c034b67d3513aab8) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/skewness` [(#17352)](https://github.com/stdlib-js/stdlib/pull/17352) _(by Razeen Shaheed)_
-   [`ed08626`](https://github.com/stdlib-js/stdlib/commit/ed08626567f6b04a693526ac8bfb66d3f442d183) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/quantile` [(#17351)](https://github.com/stdlib-js/stdlib/pull/17351) _(by Razeen Shaheed)_
-   [`17944a6`](https://github.com/stdlib-js/stdlib/commit/17944a67b741c9f0eb1b0c9870a9ea840cb2d312) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/mode` [(#17350)](https://github.com/stdlib-js/stdlib/pull/17350) _(by Razeen Shaheed)_
-   [`175473e`](https://github.com/stdlib-js/stdlib/commit/175473ec241fa071ac944808ef2bd1e52afe8673) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/logpdf` [(#17349)](https://github.com/stdlib-js/stdlib/pull/17349) _(by Razeen Shaheed)_
-   [`969ce39`](https://github.com/stdlib-js/stdlib/commit/969ce391bb6491f6ca73f5d82c8479f86c7a96b0) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/logcdf` [(#17348)](https://github.com/stdlib-js/stdlib/pull/17348) _(by Razeen Shaheed)_
-   [`eb0e0b0`](https://github.com/stdlib-js/stdlib/commit/eb0e0b0e4c71656e481fab5f4745328e19de0c9c) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/kurtosis` [(#17347)](https://github.com/stdlib-js/stdlib/pull/17347) _(by Razeen Shaheed)_
-   [`107a4fe`](https://github.com/stdlib-js/stdlib/commit/107a4fe5c2e933adc71e1be1a01d7fff05e4f2c7) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/cdf` [(#17346)](https://github.com/stdlib-js/stdlib/pull/17346) _(by Razeen Shaheed)_
-   [`e398989`](https://github.com/stdlib-js/stdlib/commit/e3989894e8dbdcd7eb6fd513c277039b6854752c) - **docs:** update namespace table of contents [(#17266)](https://github.com/stdlib-js/stdlib/pull/17266) _(by stdlib-bot)_
-   [`a681c05`](https://github.com/stdlib-js/stdlib/commit/a681c05d03576f51d9783d5b8e35265b1709fb29) - **docs:** fix examples and descriptions [(#17141)](https://github.com/stdlib-js/stdlib/pull/17141) _(by stdlib-bot)_
-   [`4f70a0f`](https://github.com/stdlib-js/stdlib/commit/4f70a0ff835321a572b652c3d4633cb8944e7fd7) - **feat:** add `stats/base/dists/wald` namespace [(#15861)](https://github.com/stdlib-js/stdlib/pull/15861) _(by Manit Roy, Karan Anand, Philipp Burckhardt)_
-   [`8fb16e7`](https://github.com/stdlib-js/stdlib/commit/8fb16e7267f1b81c98367d08c83c613bf85e7a8f) - **feat:** add `stats/base/dists/wald/ctor` [(#15859)](https://github.com/stdlib-js/stdlib/pull/15859) _(by Manit Roy, Karan Anand)_
-   [`c6715e3`](https://github.com/stdlib-js/stdlib/commit/c6715e38ab34447ece180876f5dec9ab09917d74) - **refactor:** use `constants/float64/nan` in `stats/base/dists/wald/mean` [(#16854)](https://github.com/stdlib-js/stdlib/pull/16854) _(by Kartik)_
-   [`78ad2fa`](https://github.com/stdlib-js/stdlib/commit/78ad2fa5dbb12ce808dec93197d5343745ff91b8) - **docs:** normalize trailing newlines in REPL help texts [(#16420)](https://github.com/stdlib-js/stdlib/pull/16420) _(by Philipp Burckhardt)_
-   [`d0a642c`](https://github.com/stdlib-js/stdlib/commit/d0a642cd975e8ecdf5d7b54f137732cb36253a11) - **docs:** update parameter type [(#15002)](https://github.com/stdlib-js/stdlib/pull/15002) _(by Philipp Burckhardt)_
-   [`30e3116`](https://github.com/stdlib-js/stdlib/commit/30e31169773fecb73cef596931064d92513d993c) - **chore:** clean-up [(#14969)](https://github.com/stdlib-js/stdlib/pull/14969) _(by Philipp Burckhardt)_
-   [`0fdb09d`](https://github.com/stdlib-js/stdlib/commit/0fdb09de594a955236c5f03fc9beb86dd761e914) - **docs:** fix JSDoc types [(#14878)](https://github.com/stdlib-js/stdlib/pull/14878) _(by Philipp Burckhardt)_
-   [`66cb6cf`](https://github.com/stdlib-js/stdlib/commit/66cb6cfb61b00baaa2645d4941302a1a43aa8282) - **docs:** update Markdown equation elements [(#14459)](https://github.com/stdlib-js/stdlib/pull/14459) _(by stdlib-bot)_
-   [`f51d7fe`](https://github.com/stdlib-js/stdlib/commit/f51d7fed453924f3d346c8591c5542dfa9955c5d) - **fix:** avoid overflow and duplicate computation [(#14446)](https://github.com/stdlib-js/stdlib/pull/14446) _(by Philipp Burckhardt)_
-   [`0902b03`](https://github.com/stdlib-js/stdlib/commit/0902b03d126d351193fd22733163bf277d4306ee) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`226a7e5`](https://github.com/stdlib-js/stdlib/commit/226a7e5c0ec410f2ac509ffebf39791eaf96114b) - **docs:** update Markdown equation SVGs _(by stdlib-bot)_
-   [`76d80cc`](https://github.com/stdlib-js/stdlib/commit/76d80cc4bab398ee4335d7c604171b367882da64) - **fix:** avoid overflow in `stats/base/dists/wald/logpdf` [(#14412)](https://github.com/stdlib-js/stdlib/pull/14412) _(by Philipp Burckhardt)_
-   [`746050a`](https://github.com/stdlib-js/stdlib/commit/746050ae2954c91ef631a80df06ef8eefed73ceb) - **chore:** remove unused header _(by Athan Reines)_
-   [`df8d0e7`](https://github.com/stdlib-js/stdlib/commit/df8d0e727dd916dc8b74faddab08e11f8ddee3c5) - **feat:** add `stats/base/dists/wald/quantile` [(#13722)](https://github.com/stdlib-js/stdlib/pull/13722) _(by Neeraj Pathak, Philipp Burckhardt)_
-   [`bebe2dc`](https://github.com/stdlib-js/stdlib/commit/bebe2dcc1da7792fde08ff562a766c534950ca49) - **feat:** add `stats/base/dists/wald/logcdf` [(#13880)](https://github.com/stdlib-js/stdlib/pull/13880) _(by Neeraj Pathak, Philipp Burckhardt)_
-   [`47b5192`](https://github.com/stdlib-js/stdlib/commit/47b5192079de3a49f9713d5643dc3b48aa7fc7cf) - **feat:** add `stats/base/dists/wald/logpdf` [(#13884)](https://github.com/stdlib-js/stdlib/pull/13884) _(by Neeraj Pathak, Philipp Burckhardt)_
-   [`30684c6`](https://github.com/stdlib-js/stdlib/commit/30684c67969ef0e85110c985d4dbead7bf5a7e66) - **feat:** add `stats/base/dists/wald/stdev` [(#13746)](https://github.com/stdlib-js/stdlib/pull/13746) _(by Neeraj Pathak, Philipp Burckhardt)_
-   [`ad94429`](https://github.com/stdlib-js/stdlib/commit/ad944294ccfe76a87926468637863f127fc005c4) - **docs:** update Markdown equation elements [(#13995)](https://github.com/stdlib-js/stdlib/pull/13995) _(by stdlib-bot)_
-   [`f1c6572`](https://github.com/stdlib-js/stdlib/commit/f1c65722a3e378195187b5c815f50cbda36e1e3d) - **feat:** add `stats/base/dists/wald/mgf` [(#12399)](https://github.com/stdlib-js/stdlib/pull/12399) _(by Manit Roy, Athan Reines, Philipp Burckhardt)_
-   [`01a27ec`](https://github.com/stdlib-js/stdlib/commit/01a27ec5dc2458180b2632fe68b4ed8892591ee9) - **feat:** add `stats/base/dists/wald/cdf` [(#9709)](https://github.com/stdlib-js/stdlib/pull/9709) _(by Neeraj Pathak, Athan Reines, Philipp Burckhardt)_
-   [`f25221d`](https://github.com/stdlib-js/stdlib/commit/f25221d5fcb5e84cb0ad4951db6f08f254c12d15) - **docs:** update Markdown equation elements _(by stdlib-bot)_
-   [`2cee50a`](https://github.com/stdlib-js/stdlib/commit/2cee50a75da1437551b91682b8785dbae8ab897f) - **docs:** update Markdown equation elements [(#13547)](https://github.com/stdlib-js/stdlib/pull/13547) _(by stdlib-bot, Athan Reines)_
-   [`36ee366`](https://github.com/stdlib-js/stdlib/commit/36ee366130c07464017ccf0b49b9645a8f644a5f) - **chore:** clean-up [(#13539)](https://github.com/stdlib-js/stdlib/pull/13539) _(by Philipp Burckhardt)_
-   [`ca49ceb`](https://github.com/stdlib-js/stdlib/commit/ca49ceb1e17979e0ecb77bc50dedd14b7515b46f) - **refactor:** rename internal variable [(#13167)](https://github.com/stdlib-js/stdlib/pull/13167) _(by Philipp Burckhardt)_
-   [`bda2f4f`](https://github.com/stdlib-js/stdlib/commit/bda2f4fb4139dafb4df5870d8507894521ea61be) - **test:** collapse exact-match guard in `stats/base/dists/wald` tests [(#11880)](https://github.com/stdlib-js/stdlib/pull/11880) _(by Philipp Burckhardt)_
-   [`ca7e8b6`](https://github.com/stdlib-js/stdlib/commit/ca7e8b61d15d5a8ae667120271b133154cc305a5) - **test:** adjust tolerances and simplify assertions _(by Athan Reines)_
-   [`eeaf7c4`](https://github.com/stdlib-js/stdlib/commit/eeaf7c480e06551fd84cf6966143031a4e855505) - **refactor:** reduce number of arithmetic operations _(by Athan Reines)_
-   [`4479454`](https://github.com/stdlib-js/stdlib/commit/44794544dd42a8689596d1a6be15d59fa9de328f) - **feat:** add `stats/base/dists/wald/mode` [(#10205)](https://github.com/stdlib-js/stdlib/pull/10205) _(by Manit Roy, Philipp Burckhardt)_
-   [`bd60a20`](https://github.com/stdlib-js/stdlib/commit/bd60a209ca4b0989663edbbc591bc7da80294827) - **build:** update R version to 4.2.0 in lint workflows [(#11262)](https://github.com/stdlib-js/stdlib/pull/11262) _(by Mara Averick)_
-   [`6c58908`](https://github.com/stdlib-js/stdlib/commit/6c58908473e2462a6155d2cc1af1ccd045bc7eb1) - **docs:** update related packages sections [(#10328)](https://github.com/stdlib-js/stdlib/pull/10328) _(by stdlib-bot)_
-   [`8d7f767`](https://github.com/stdlib-js/stdlib/commit/8d7f767735bb60e4ef54292f14da380f077fa953) - **test:** remove non-equal branch when testing against fixtures _(by Philipp Burckhardt)_
-   [`a0c2995`](https://github.com/stdlib-js/stdlib/commit/a0c2995765caeb58bd72a0f9031f9d247c9a2cb0) - **test:** use Distributions for fixtures generation for independent verification _(by Philipp Burckhardt)_
-   [`f884c94`](https://github.com/stdlib-js/stdlib/commit/f884c94958214a509cf48747280543d3b5ec396f) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`33e3d9f`](https://github.com/stdlib-js/stdlib/commit/33e3d9f96ce3fc32b31dd3f46a017c92b73b0425) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`0f2ea57`](https://github.com/stdlib-js/stdlib/commit/0f2ea572ed30d6c259cb103182a1237ec430b983) - **feat:** add Wald distribution variance package [(#9730)](https://github.com/stdlib-js/stdlib/pull/9730) _(by Manit Roy)_
-   [`3088f39`](https://github.com/stdlib-js/stdlib/commit/3088f3987094c907d9b81fbdeeea5ac58a915ac3) - **feat:** add implementation of `stats/base/dists/wald/kurtosis` [(#10216)](https://github.com/stdlib-js/stdlib/pull/10216) _(by Bhargav Dabhade, Philipp Burckhardt)_
-   [`96f2808`](https://github.com/stdlib-js/stdlib/commit/96f28086b0a4bf03556f5ba91078d68c1823a27d) - **feat:** add implementation of `stats/base/dists/wald/skewness` [(#10206)](https://github.com/stdlib-js/stdlib/pull/10206) _(by Bhargav Dabhade, Philipp Burckhardt)_
-   [`f5f5199`](https://github.com/stdlib-js/stdlib/commit/f5f5199a93a6a91e708a30552586919367ba2289) - **bench:** update random value generation [(#9989)](https://github.com/stdlib-js/stdlib/pull/9989) _(by Harsh Yadav)_
-   [`fb07e54`](https://github.com/stdlib-js/stdlib/commit/fb07e549179ee734beabf5c39c66db876cc959b5) - **chore:** clean-up _(by Athan Reines)_
-   [`48ad5e6`](https://github.com/stdlib-js/stdlib/commit/48ad5e6cd965d673404c69e4b074c2bbb5ae5869) - **chore:** clean-up _(by Athan Reines)_
-   [`ef0435b`](https://github.com/stdlib-js/stdlib/commit/ef0435b69f05fa6a8d0e7d4ee44c72e1ccff1dd9) - **feat:** add Wald distribution PDF [(#9324)](https://github.com/stdlib-js/stdlib/pull/9324) _(by Manit Roy)_
-   [`92d23f5`](https://github.com/stdlib-js/stdlib/commit/92d23f56523bf43782063a7a00b4499502ac1c38) - **feat:** add Wald distribution mean [(#9502)](https://github.com/stdlib-js/stdlib/pull/9502) _(by Manit Roy, Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 10 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Bhargav Dabhade
-   Harsh Yadav
-   Karan Anand
-   Kartik
-   Manit Roy
-   Mara Averick
-   Neeraj Pathak
-   Philipp Burckhardt
-   Razeen Shaheed

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

