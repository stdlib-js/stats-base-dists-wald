<!--

@license Apache-2.0

Copyright (c) 2026 The Stdlib Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

-->


<details>
  <summary>
    About stdlib...
  </summary>
  <p>We believe in a future in which the web is a preferred environment for numerical computation. To help realize this future, we've built stdlib. stdlib is a standard library, with an emphasis on numerical and scientific computation, written in JavaScript (and C) for execution in browsers and in Node.js.</p>
  <p>The library is fully decomposable, being architected in such a way that you can swap out and mix and match APIs and functionality to cater to your exact preferences and use cases.</p>
  <p>When you use stdlib, you can be absolutely certain that you are using the most thorough, rigorous, well-written, studied, documented, tested, measured, and high-quality code out there.</p>
  <p>To join us in bringing numerical computing to the web, get started by checking us out on <a href="https://github.com/stdlib-js/stdlib">GitHub</a>, and please consider <a href="https://opencollective.com/stdlib">financially supporting stdlib</a>. We greatly appreciate your continued support!</p>
</details>

# Wald

[![NPM version][npm-image]][npm-url] [![Build Status][test-image]][test-url] [![Coverage Status][coverage-image]][coverage-url] <!-- [![dependencies][dependencies-image]][dependencies-url] -->

> Wald distribution.

<section class="installation">

## Installation

```bash
npm install @stdlib/stats-base-dists-wald
```

Alternatively,

-   To load the package in a website via a `script` tag without installation and bundlers, use the [ES Module][es-module] available on the [`esm`][esm-url] branch (see [README][esm-readme]).
-   If you are using Deno, visit the [`deno`][deno-url] branch (see [README][deno-readme] for usage intructions).
-   For use in Observable, or in browser/node environments, use the [Universal Module Definition (UMD)][umd] build available on the [`umd`][umd-url] branch (see [README][umd-readme]).

The [branches.md][branches-url] file summarizes the available branches and displays a diagram illustrating their relationships.

To view installation and usage instructions specific to each branch build, be sure to explicitly navigate to the respective README files on each branch, as linked to above.

</section>

<section class="usage">

## Usage

```javascript
var wald = require( '@stdlib/stats-base-dists-wald' );
```

#### wald

[Wald][wald-distribution] (inverse Gaussian) distribution.

```javascript
var dist = wald;
// returns {...}
```

The namespace contains the following distribution functions:

<!-- <toc pattern="*+(cdf|pdf|mgf|quantile)*"> -->

<div class="namespace-toc">

-   <span class="signature">[`cdf( x, mu, lambda )`][@stdlib/stats/base/dists/wald/cdf]</span><span class="delimiter">: </span><span class="description">Wald distribution cumulative distribution function.</span>
-   <span class="signature">[`logcdf( x, mu, lambda )`][@stdlib/stats/base/dists/wald/logcdf]</span><span class="delimiter">: </span><span class="description">Wald distribution natural logarithm of cumulative distribution function.</span>
-   <span class="signature">[`logpdf( x, mu, lambda )`][@stdlib/stats/base/dists/wald/logpdf]</span><span class="delimiter">: </span><span class="description">Wald distribution natural logarithm of probability density function (PDF).</span>
-   <span class="signature">[`mgf( t, mu, lambda )`][@stdlib/stats/base/dists/wald/mgf]</span><span class="delimiter">: </span><span class="description">Wald distribution moment-generating function (MGF).</span>
-   <span class="signature">[`pdf( x, mu, lambda )`][@stdlib/stats/base/dists/wald/pdf]</span><span class="delimiter">: </span><span class="description">Wald distribution probability density function (PDF).</span>
-   <span class="signature">[`quantile( p, mu, lambda )`][@stdlib/stats/base/dists/wald/quantile]</span><span class="delimiter">: </span><span class="description">Wald distribution quantile function.</span>

</div>

<!-- </toc> -->

The namespace contains the following functions for calculating distribution properties:

<!-- <toc pattern="*+(kurtosis|mean|mode|skewness|stdev|variance)*"> -->

<div class="namespace-toc">

-   <span class="signature">[`kurtosis( mu, lambda )`][@stdlib/stats/base/dists/wald/kurtosis]</span><span class="delimiter">: </span><span class="description">Wald distribution excess kurtosis.</span>
-   <span class="signature">[`mean( mu, lambda )`][@stdlib/stats/base/dists/wald/mean]</span><span class="delimiter">: </span><span class="description">Wald distribution expected value.</span>
-   <span class="signature">[`mode( mu, lambda )`][@stdlib/stats/base/dists/wald/mode]</span><span class="delimiter">: </span><span class="description">Wald distribution mode.</span>
-   <span class="signature">[`skewness( mu, lambda )`][@stdlib/stats/base/dists/wald/skewness]</span><span class="delimiter">: </span><span class="description">Wald distribution skewness.</span>
-   <span class="signature">[`stdev( mu, lambda )`][@stdlib/stats/base/dists/wald/stdev]</span><span class="delimiter">: </span><span class="description">Wald distribution standard deviation.</span>
-   <span class="signature">[`variance( mu, lambda )`][@stdlib/stats/base/dists/wald/variance]</span><span class="delimiter">: </span><span class="description">Wald distribution variance.</span>

</div>

<!-- </toc> -->

The namespace contains a constructor function for creating a [Wald][wald-distribution] distribution object.

<!-- <toc pattern="*ctor*"> -->

<div class="namespace-toc">

-   <span class="signature">[`Wald( [mu, lambda] )`][@stdlib/stats/base/dists/wald/ctor]</span><span class="delimiter">: </span><span class="description">Wald distribution constructor.</span>

</div>

<!-- </toc> -->

```javascript
var Wald = require( '@stdlib/stats-base-dists-wald' ).Wald;

var dist = new Wald( 2.0, 4.0 );

var y = dist.pdf( 0.8 );
// returns ~0.453
```

</section>

<!-- /.usage -->

<section class="examples">

## Examples

<!-- eslint no-undef: "error" -->

```javascript
var wald = require( '@stdlib/stats-base-dists-wald' );

/*
* The Wald (inverse Gaussian) distribution is parameterized by mean `mu` and shape parameter `lambda`.
*/

var mu = 20.0;
var lambda = 60.0;

// Compute the mean:
var m = wald.mean( mu, lambda );
// returns 20.0

// Compute the mode:
var md = wald.mode( mu, lambda );
// returns ~12.361

// Compute the variance:
var s2 = wald.variance( mu, lambda );
// returns ~133.333

// Compute the standard deviation:
var sigma = wald.stdev( mu, lambda );
// returns ~11.547

// Compute the skewness:
var skew = wald.skewness( mu, lambda );
// returns ~1.732

// Compute the excess kurtosis:
var kappa = wald.kurtosis( mu, lambda );
// returns 5.0

// Evaluate the PDF at x = 20.0:
var y = wald.pdf( 20.0, mu, lambda );
// returns ~0.0345

// Evaluate the CDF at x = 20.0:
var p = wald.cdf( 20.0, mu, lambda );
// returns ~0.607

// Evaluate the logPDF at x = 20.0:
var ly = wald.logpdf( 20.0, mu, lambda );
// returns ~-3.365

// Evaluate the logCDF at x = 20.0:
var lp = wald.logcdf( 20.0, mu, lambda );
// returns ~-0.499

// Compute the 50th percentile:
var q = wald.quantile( 0.5, mu, lambda );
// returns ~17.193

// Evaluate the MGF at t = 0.01:
var m0 = wald.mgf( 0.01, mu, lambda );
// returns ~1.23
```

</section>

<!-- /.examples -->

<!-- Section for related `stdlib` packages. Do not manually edit this section, as it is automatically populated. -->

<section class="related">

</section>

<!-- /.related -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->


<section class="main-repo" >

* * *

## Notice

This package is part of [stdlib][stdlib], a standard library for JavaScript and Node.js, with an emphasis on numerical and scientific computing. The library provides a collection of robust, high performance libraries for mathematics, statistics, streams, utilities, and more.

For more information on the project, filing bug reports and feature requests, and guidance on how to develop [stdlib][stdlib], see the main project [repository][stdlib].

#### Community

[![Chat][chat-image]][chat-url]

---

## License

See [LICENSE][stdlib-license].


## Copyright

Copyright &copy; 2016-2026. The Stdlib [Authors][stdlib-authors].

</section>

<!-- /.stdlib -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="links">

[npm-image]: http://img.shields.io/npm/v/@stdlib/stats-base-dists-wald.svg
[npm-url]: https://npmjs.org/package/@stdlib/stats-base-dists-wald

[test-image]: https://github.com/stdlib-js/stats-base-dists-wald/actions/workflows/test.yml/badge.svg?branch=main
[test-url]: https://github.com/stdlib-js/stats-base-dists-wald/actions/workflows/test.yml?query=branch:main

[coverage-image]: https://img.shields.io/codecov/c/github/stdlib-js/stats-base-dists-wald/main.svg
[coverage-url]: https://codecov.io/github/stdlib-js/stats-base-dists-wald?branch=main

<!--

[dependencies-image]: https://img.shields.io/david/stdlib-js/stats-base-dists-wald.svg
[dependencies-url]: https://david-dm.org/stdlib-js/stats-base-dists-wald/main

-->

[chat-image]: https://img.shields.io/badge/zulip-join_chat-brightgreen.svg
[chat-url]: https://stdlib.zulipchat.com

[stdlib]: https://github.com/stdlib-js/stdlib

[stdlib-authors]: https://github.com/stdlib-js/stdlib/graphs/contributors

[umd]: https://github.com/umdjs/umd
[es-module]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules

[deno-url]: https://github.com/stdlib-js/stats-base-dists-wald/tree/deno
[deno-readme]: https://github.com/stdlib-js/stats-base-dists-wald/blob/deno/README.md
[umd-url]: https://github.com/stdlib-js/stats-base-dists-wald/tree/umd
[umd-readme]: https://github.com/stdlib-js/stats-base-dists-wald/blob/umd/README.md
[esm-url]: https://github.com/stdlib-js/stats-base-dists-wald/tree/esm
[esm-readme]: https://github.com/stdlib-js/stats-base-dists-wald/blob/esm/README.md
[branches-url]: https://github.com/stdlib-js/stats-base-dists-wald/blob/main/branches.md

[stdlib-license]: https://raw.githubusercontent.com/stdlib-js/stats-base-dists-wald/main/LICENSE

[wald-distribution]: https://en.wikipedia.org/wiki/Inverse_Gaussian_distribution

<!-- <toc-links> -->

[@stdlib/stats/base/dists/wald/ctor]: https://github.com/stdlib-js/stats-base-dists-wald-ctor

[@stdlib/stats/base/dists/wald/kurtosis]: https://github.com/stdlib-js/stats-base-dists-wald-kurtosis

[@stdlib/stats/base/dists/wald/mean]: https://github.com/stdlib-js/stats-base-dists-wald-mean

[@stdlib/stats/base/dists/wald/mode]: https://github.com/stdlib-js/stats-base-dists-wald-mode

[@stdlib/stats/base/dists/wald/skewness]: https://github.com/stdlib-js/stats-base-dists-wald-skewness

[@stdlib/stats/base/dists/wald/stdev]: https://github.com/stdlib-js/stats-base-dists-wald-stdev

[@stdlib/stats/base/dists/wald/variance]: https://github.com/stdlib-js/stats-base-dists-wald-variance

[@stdlib/stats/base/dists/wald/cdf]: https://github.com/stdlib-js/stats-base-dists-wald-cdf

[@stdlib/stats/base/dists/wald/logcdf]: https://github.com/stdlib-js/stats-base-dists-wald-logcdf

[@stdlib/stats/base/dists/wald/logpdf]: https://github.com/stdlib-js/stats-base-dists-wald-logpdf

[@stdlib/stats/base/dists/wald/mgf]: https://github.com/stdlib-js/stats-base-dists-wald-mgf

[@stdlib/stats/base/dists/wald/pdf]: https://github.com/stdlib-js/stats-base-dists-wald-pdf

[@stdlib/stats/base/dists/wald/quantile]: https://github.com/stdlib-js/stats-base-dists-wald-quantile

<!-- </toc-links> -->

</section>

<!-- /.links -->
