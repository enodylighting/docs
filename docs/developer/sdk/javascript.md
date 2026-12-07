# JavaScript SDK

The JavaScript package is named `@enody/enody`. It targets modern ESM
applications and provides the browser and Node.js SDK surface for EP01 discovery,
control, spectral data, optimization helpers, and firmware updates.

The package uses conditional exports:

- Browser builds use WebSerial.
- Node.js scripts use the Node serial backend.
- The same `@enody/enody` import path works in both environments.

## Install

```bash
npm install @enody/enody
```

The package requires Node.js 18 or newer for Node-based tooling.

## Discover and connect

```js
import { UsbEnvironment } from '@enody/enody';

const environment = new UsbEnvironment();
const runtimes = await environment.runtimes();

if (runtimes.length === 0) {
  throw new Error('No Enody devices found.');
}

const runtime = runtimes[0];
const host = await runtime.host();

console.log(`Host ${host.identifier()} (v${host.versionString})`);
```

In browser apps, `UsbEnvironment.runtimes()` uses WebSerial. If the page has no
previously granted ports, the SDK can prompt the user to pick an EP01 serial
device. In Node.js, `runtimes()` connects to every matching serial port; call
`runtimes({ path })` to target a specific one. `ENODY_PORT` names the port only
when the Node backend picks one itself, as `Runtime.connect()` does when given
no port.

## Firmware versions

The SDK speaks the protocol of EP01 firmware 0.3.0 and later
(`FIRMWARE_VERSION_MIN`). A connection asks Host Info first, which every firmware
answers, so `runtime.version()` reports what an older host runs. Every other
command to a host below 0.3.0 fails with `OutdatedError`, whose `version` is the
version the host runs. Update such a host first; see [Update EP01](#update-ep01).

```js
import { FIRMWARE_VERSION_MIN, UpdateTarget } from '@enody/enody';

if (runtime.version().compare(FIRMWARE_VERSION_MIN) < 0) {
  const target = await UpdateTarget.fromRuntime(runtime);
  const version = await target.recommendedFirmware();
  if (version) {
    await target.updateDevice(version);
  }
}
```

## Traverse fixtures, sources, and emitters

```js
const fixtures = await host.fixtures();

for (const fixture of fixtures) {
  console.log('fixture', fixture.identifier());

  for (const source of await fixture.sources()) {
    console.log('  source', source.identifier());

    for (const emitter of await source.emitters()) {
      const data = await emitter.spectralData();
      console.log('    emitter', emitter.identifier(), data.sampleCount());
    }
  }
}
```

Device-backed methods are asynchronous because they may issue protocol commands
over USB serial.

## Display built-in modes

```js
import { Configuration, Flux } from '@enody/enody';

const fixture = (await host.fixtures())[0];

await fixture.display(Configuration.blackbody(4000), Flux.relative(0.8));
await fixture.display(Configuration.chromatic(0.3127, 0.3290), Flux.relative(0.5));
```

Convenience helpers are available on fixtures:

```js
await fixture.setCCT(4000, 0.8);
await fixture.setChromaticity(0.3127, 0.3290, 0.5);
await fixture.setManual(1.0);
```

## Timed transitions

```js
import { Configuration, Flux, Transition } from '@enody/enody';

const current = await fixture.state();
const ended = await fixture.transition(Transition.linear(
  { configuration: Configuration.blackbody(2700), flux: Flux.relative(0.4) },
  1500,
));
```

`Transition.linear()` takes its duration in milliseconds. `state()` returns the
target state, `{ configuration, flux }`, and `transition()` resolves with the
state the transition ended in. Sources have the same methods.

## Manual emitter control

```js
import { Configuration, Flux } from '@enody/enody';

const source = (await fixture.sources())[0];

for (const emitter of await source.emitters()) {
  await emitter.setFlux(Flux.relative(0.25));
}

await fixture.display(Configuration.manual(), Flux.relative(1.0));
```

## Subscribe to events

```js
import { Subjects, eventSubject } from '@enody/enody';

await runtime.unsubscribeAll();
runtime.onEvent((message) => {
  console.log(eventSubject(message.event), message.event);
});
await runtime.subscribe(Subjects.fixtureState);
await runtime.subscribe(Subjects.gestures);
```

Firmware pushes events to a connection that subscribes with a subject filter:
`*` matches one token and a final `>` the rest. `Subjects` names the ones it
pushes: `fixtureState`, `gestures`, and `internal`. Pushed events reach the
listeners passed to `runtime.onEvent()`, which returns a function that removes
its listener. Touch gestures arrive as `tap` and `hold` events whose `taps` is
the number of taps in a row, the last one held for `hold`, and a `holdEnd` event
ends the hold. A USB subscription lasts until it is removed or the fixture
restarts, so start with `unsubscribeAll()`.

## WiFi setup

WiFi setup runs over an already trusted USB or WebSerial connection:

```js
const networks = await host.wifiScan();
console.log(networks.map((network) => network.network?.ssid));

await host.wifiJoin('Studio WiFi', 'network-password');
```

Pass an empty password for open networks. The lower-level
`networkScan(networkInterface, filters)` and
`networkJoin(networkInterface, network, credentials)` take the
`NetworkInterface` to use, and `networkInterfaces()` lists the ones a host has.

## Runtime settings and presets

The SDK can read and write public runtime settings, including the EP01
configuration preset setting used by host tooling:

```js
import { Configuration } from '@enody/enody';

const presets = await runtime.configurationPresets();
presets.push(Configuration.blackbody(2700));

await runtime.setConfigurationPresets(presets);
```

## Diagnostics

Transport diagnostics are quiet by default. During hardware bring-up or support
sessions, pass a console-like logger or `debug: true`:

```js
const environment = new UsbEnvironment({ logger: console });
```

Command timeouts reject with `code: 'ENODY_COMMAND_TIMEOUT'`. Device errors
include `deviceError` (`{ type, name }`, with `ErrorType` naming the types) and
`command` fields for application-level handling.

## Work with sample data

The package bundles the same fixture-shaped sample data used by the other SDKs:

```js
import { sampleFixture, sampleSource, sampleEmitter } from '@enody/enody';

const fixture = sampleFixture();
const source = sampleSource();
const emitter = sampleEmitter();

console.log(fixture.identifier(), source.identifier(), emitter.identifier());
```

## Optimization helpers

The JavaScript SDK includes typed-array helpers for spectral matching,
chromaticity work, blackbody spectra, plant band metrics, and optimizer loops.

```js
import {
  SpectralOptimizer,
  cieXAction,
  cieYAction,
  cieZAction,
  sampleSource,
} from '@enody/enody';

const source = sampleSource();
const emitters = await source.emitters();

const spdMatrix = new Float32Array(emitters.length * 401);
for (let i = 0; i < emitters.length; i += 1) {
  const values = (await emitters[i].spectralData()).values();
  spdMatrix.set(values, i * 401);
}

const optimizer = new SpectralOptimizer({
  spdMatrix,
  numEmitters: emitters.length,
  cieX: new Float32Array(cieXAction()),
  cieY: new Float32Array(cieYAction()),
  cieZ: new Float32Array(cieZAction()),
});

optimizer.setTargetChromaticity(0.3127, 0.3290);
optimizer.step();
```

## Update EP01

```js
import { UpdateTarget } from '@enody/enody';

const [target] = await UpdateTarget.discover();
const version = await target.recommendedFirmware();

if (version) {
  await target.updateDevice(version, {
    onLog: console.log,
  });
}
```

`recommendedFirmware()` is the newest offered version when it is newer than the
host runs, and `null` otherwise. `availableFirmware()` lists the offered
versions, newest first, and `updateDevice()` writes any of them. It downloads
every region and checks its length and SHA-256 against the offer before writing
anything, then waits for the host to come back running that version.

A host below 0.3.0 asked for a later version takes 0.3.0 first, which moves its
settings. `updatePlan(version)` lists the versions `updateDevice(version)` writes,
in order, and `onProgress(index, written, total)` counts their regions in that
order.

By default, the updater reads the versions offered to each host from
`https://api.enody.lighting`. When the API answers other than 200, the call fails
with `FirmwareApiError`, which carries the HTTP `status`, the refusal's
`problemType`, and any `retryAfter` seconds. In local development, pass `apiUrl`
to point at a stand-in such as a local proxy:

```js
const [target] = await UpdateTarget.discover({ apiUrl: 'http://localhost:8080' });
```

## API overview

Primary exports include:

- `UsbEnvironment`, `Runtime`, `Host`, `Fixture`, `Source`, `Emitter`
- `Configuration`, `Flux`, `Transition`, `Version`, `FIRMWARE_VERSION_MIN`, `OutdatedError`
- `Network`, `NetworkCredentials`, `NetworkInterface`, `WifiAuth`, `WifiNetwork`
- `Subjects`, `eventSubject`, `subjectMatches`
- `ErrorType`, `errorTypeName`, `describeCommand`
- `sampleFixture`, `sampleSource`, `sampleEmitter`
- `SpectralOptimizer`, `GPUCompute`, `computeChromaticity`, `computeSSI`
- `UpdateTarget`, `FirmwareApiError`, `NOT_FOUND_PROBLEM`, `ESPFlasher`
- `CONFIGURATION_PRESETS_KEY`

