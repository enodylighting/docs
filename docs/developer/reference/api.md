# API summary

This page is a quick public API map for the current public SDKs. The Rust SDK is
the core SDK and CLI surface. The Python bindings and the JavaScript SDK follow
the same 0.3.0 model. The 0.3.0 SDKs talk to EP01 firmware 0.3.0 and later.

Authoritative package and source locations:

- Rust crate: [crates.io `enody`](https://crates.io/crates/enody)
- Rust SDK source: [enodylighting/enody-rs](https://github.com/enodylighting/enody-rs)
- Python package: [PyPI `enody`](https://pypi.org/project/enody/)
- Python SDK source: [enodylighting/enody-py](https://github.com/enodylighting/enody-py)
- JavaScript package: [npm `@enody/enody`](https://www.npmjs.com/package/@enody/enody)
- JavaScript SDK source: [enodylighting/enody-js](https://github.com/enodylighting/enody-js)

Use those sources for exact signatures when a page here summarizes behavior.

## Core types

Rust and Python names are shown in their native casing. JavaScript uses
camelCase for several equivalent methods.

| Type | Purpose |
| --- | --- |
| `Configuration` | Display intent: blackbody, chromaticity, manual, flux, or spectral. |
| `Flux` | Flux target, currently represented as relative output. |
| `Chromaticity` | CIE 1931 `(x, y)` coordinate. |
| `SpectralSample` | Wavelength and measurement pair. |
| `SpectralData` | Collection of spectral samples. |
| `Transition` | Target configuration and flux plus a linear duration for a timed fixture or source transition. |
| `Token` | WiFi authorization token in Rust and Python; JavaScript exposes token generation and codec helpers. |
| `TokenStore` | Load, save, and upsert WiFi tokens in Rust and Python. |

## Discovery

| Type / function | Purpose |
| --- | --- |
| `UsbEnvironment` | Discover USB-attached devices in Rust, Python, and JavaScript. |
| `WifiEnvironment` | Discover saved-token WiFi devices in Rust and Python. |
| `WifiConnection::discover_token_generation_devices()` | Find EP01 devices ready for WiFi token generation in Rust. |
| `discover_runtimes()` | Python helper that combines USB and WiFi discovery. |

## Runtime hierarchy

| Type | Key methods |
| --- | --- |
| `Runtime` | `host()`, `connect()`, `disconnect()`, `is_connected()`, `enable_logging()`, `generate_token()`, `subscribe()`, `unsubscribe()`, `unsubscribe_all()`, `subscriptions()` |
| `Host` | `identifier()`, `version()`, `fixtures()`, `wifi_scan()`, `wifi_join()` |
| `Fixture` | `identifier()`, `sources()`, `display()`, `state()`, `transition()` |
| `Source` | `identifier()`, `emitters()`, `display()`, `state()`, `transition()`, `tensor()` |
| `Emitter` | `identifier()`, `spectral_data()`, `set_flux()`, `tensor()` |

`state()` is in Rust and JavaScript. Against firmware older than 0.3.0,
`host()` still answers and every other command fails as outdated:
`enody::Error::Outdated` in Rust, `OutdatedError` in JavaScript.

## Events

Subscriptions take NATS-style subject patterns: `*` matches one token and a
final `>` matches the rest. Pushed events arrive through `next_message()` in
Rust, `next_event()` in Python, and `onEvent()` in JavaScript.

| Subject | Pushed event |
| --- | --- |
| `dev.enody.event.fixture.state` | The state a fixture shows: the current one on subscribing, then each new one at once, and periodically while it changes. |
| `dev.enody.event.runtime.gesture.tap` | `Tap(n)`: `n` taps in a row. |
| `dev.enody.event.runtime.gesture.hold` | `Hold(n)`: `n` taps in a row, the last one held. |
| `dev.enody.event.runtime.gesture.hold-end` | `HoldEnd`: the end of a hold. |

## Update

| Type | Key methods |
| --- | --- |
| `UpdateTarget` | `attached()`, `info()`, `available_firmware()`, `update_available()`, `update_device()` |

Python and JavaScript bindings expose equivalent update flows with their native
method naming.

## Python optimization helpers

| Function | Purpose |
| --- | --- |
| `ssi(test, reference)` | Spectral Similarity Index for 301-sample tensors. |
| `cie_1931_chromaticity(t)` | CIE 1931 chromaticity coordinates. |
| `melanopic_response(t)` | Melanopic response. |
| `rhodopic_response(t)` | Rod response. |
| `s_cone_response(t)` | S-cone response. |
| `m_cone_response(t)` | M-cone response. |
| `l_cone_response(t)` | L-cone response. |
| `cie_x_response(t)` | CIE X response. |
| `cie_y_response(t)` | CIE Y response. |
| `cie_z_response(t)` | CIE Z response. |

## JavaScript optimization helpers

| Function / type | Purpose |
| --- | --- |
| `SpectralOptimizer` | Iterative optimizer for chromaticity, CCT, SSI, and plant-profile targets. |
| `AdamOptimizer` | Typed-array Adam optimizer helper. |
| `blackbodySpectrum(kelvin, wavelengths)` | Generate a normalized blackbody spectrum. |
| `computeEmission(weights, spdMatrix, numEmitters, numWavelengths)` | Mix emitter spectra from weights. |
| `computeChromaticity(emission401, cieX, cieY, cieZ)` | CIE 1931 chromaticity coordinates. |
| `computeSSI(test301, reference301)` | Spectral Similarity Index. |
| `computePlantBandMetrics(spectrum)` | Plant-band metrics for blue, green, red, and far-red ranges. |
| `melanopicResponse(distributions)` | Melanopic response. |
| `rhodopicResponse(distributions)` | Rod response. |
| `sConeResponse(distributions)` | S-cone response. |
| `mConeResponse(distributions)` | M-cone response. |
| `lConeResponse(distributions)` | L-cone response. |
| `cieXResponse(distributions)` | CIE X response. |
| `cieYResponse(distributions)` | CIE Y response. |
| `cieZResponse(distributions)` | CIE Z response. |
