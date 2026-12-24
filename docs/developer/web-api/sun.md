# Sunrise and sunset

`GET https://api.enody.lighting/sun` returns a week of sunrise and sunset times
as JSON. It needs no key, no sign-up, and no EP01.

## Ask for a place

Send `lat` and `lon` in decimal degrees:

```bash
curl "https://api.enody.lighting/sun?lat=40.7128&lon=-74.006"
```

```json
{
  "now": 1798139127,
  "location": {"lat": 40.7128, "lon": -74.006},
  "days": [
    {"sunrise": 1798114675, "sunset": 1798147989},
    {"sunrise": 1798201098, "sunset": 1798234424}
  ]
}
```

The example shows two of the seven days.

## Ask for wherever you are

Leave the coordinates out, and the API estimates the place from the caller's IP
address:

```bash
curl https://api.enody.lighting/sun
```

This suits a device or a web page, which calls from where its user is. A server
calling for its users should send their coordinates, because its own address only
places the server.

The estimate is usually the right city, rounded to a tenth of a degree. A VPN or
a mobile network can put it far away, so let people set their location when the
times matter.

## Response

| Field | Meaning |
| --- | --- |
| `now` | The server's time. |
| `location` | The place the times are for: your coordinates, or the estimate. `null` when the address has no known place. |
| `days` | Seven days in order, starting with the current day at `location`. Empty when `location` is `null`. |
| `sunrise`, `sunset` | `null` on a day when the sun stays up or stays down. |

Every time is in Unix seconds, so it needs no time zone. Times earlier in the
current day are in the past.

Below 60° of latitude, times are within about 2 minutes of a full astronomical
calculation. Nearer the poles they can be further off. Hills and buildings are not
taken into account.

New fields may be added. Ignore any you do not know.

## Use it from a web page

The API allows requests from any origin:

```js
const response = await fetch("https://api.enody.lighting/sun");
if (!response.ok) throw new Error(`HTTP ${response.status}`);

const { days } = await response.json();
if (days.length && days[0].sunset !== null) {
  console.log("Sunset:", new Date(days[0].sunset * 1000).toLocaleTimeString());
}
```

## Limits and errors

Each IP address can make 300 requests a minute. One answer covers a week, so once
a day is enough for most uses.

| Status | When |
| --- | --- |
| 400 | The query is not one `lat` from -90 to 90 and one `lon` from -180 to 180. The body is `application/problem+json`, and its `type` ends in `/problems/bad-coordinates`. |
| 429 | Too many requests from your address. Wait the number of seconds in `Retry-After`. |
| 503 | The API is busy or restarting. Try again later, and keep using the times you have. |

## Credit DB-IP

Places estimated from an IP address use
[IP Geolocation by DB-IP](https://db-ip.com), the DB-IP City Lite database, under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). If you show times or a
location that came from an estimate, include the same link:

```html
<a href="https://db-ip.com">IP Geolocation by DB-IP</a>
```

Answers for coordinates you send do not use DB-IP.

## Privacy

The API does not record your IP address, your coordinates, or the place it
estimated. See the [privacy policy](https://enody.lighting/privacy/).
