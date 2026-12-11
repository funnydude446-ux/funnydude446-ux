# Spike Scratch Fixture (`funnydude446-ux/funnydude446-ux`)

Jump tests (`S-14`): [Featured Stage](#featured-stage) · [Sanitisation Probe](#sanitisation-probe) · [Collapsible Check](#collapsible-check) · [Mermaid Diagram](#mermaid-diagram)

## Theme Switch `<picture>` (`S-01`, `S-03`)
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg" />
  <img alt="Sahal Mansiya — Information Technology diploma student at Government Polytechnic, Palanpur. Embedded telemetry, FastAPI &amp; NestJS backends, document pipelines, and interactive 3D/modding systems." src="./assets/masthead-light.svg" width="1000" />
</picture>

## Legacy Fragment Check (`S-04`)
<img src="./assets/masthead-dark.svg#gh-dark-mode-only" alt="Dark mode fragment test" width="420" />
<img src="./assets/masthead-light.svg#gh-light-mode-only" alt="Light mode fragment test" width="420" />

## SVG Animation Check (`S-02` — observe static vs blank)
<img src="./assets/smil-test.svg" alt="SMIL attribute animation test" width="240" />
<img src="./assets/css-anim-test.svg" alt="CSS keyframes animation test" width="240" />

## Reduced-Motion & Animated Loop (`S-05`, `S-06`)
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/static.png" />
  <img src="./assets/loop-test.gif" alt="Signal node loop animation with static reduced-motion twin" width="400" />
</picture>

*Figure key (`S-05` / `S-06`): Four Signal Thread nodes illuminated sequentially (`static.png` renders under OS `prefers-reduced-motion: reduce`).*

## Remote Image & Camo Proxy Check (`S-12`, `S-15`)
<img src="https://raw.githubusercontent.com/funnydude446-ux/spike/main/assets/static.png" alt="Remote camo-proxied image test from funnydude446-ux/spike" width="400" />

## Sanitisation Probe
<div class="probe-class" style="color: red;" data-probe="ok" align="center" onclick="void(0)">Sanitisation text probe (<code>class</code>, <code>style</code>, <code>align</code>, <code>onclick</code>)</div>
<form action="https://example.com"><button type="submit">Injected Form</button></form>
<script>window.__xssProbe = 1;</script>
<iframe src="https://example.com"></iframe>

## Featured Stage
<table>
  <tr>
    <td width="52%" valign="top">
      <img src="./assets/masthead-light.svg" alt="Two-column table cell artwork" width="100%" />
    </td>
    <td width="48%" valign="top">
      <strong>Spike Two-Column Layout Check (<code>S-10</code>)</strong><br />
      Inspect readability at <code>350 px</code>, <code>600 px</code>, and <code>830 px</code>.<br />
      <code>PROTOTYPE</code>
    </td>
  </tr>
</table>

## Collapsible Check
<details>
  <summary>Inspect pipeline steps (<code>S-09</code> keyboard toggle check)</summary>

  1. Sensor reading sampled cleanly
  2. Keyboard operability verified (`Tab` + `Enter` / `Space`)
</details>

## Mermaid Diagram
```mermaid
flowchart LR
  Sensor --> Firmware --> Server --> Screen
```

*Repository Settings (`S-16`): upload `./assets/social-preview-1280x640.png` (`4.4 KB`, `1280x640`) as Social Preview on `funnydude446-ux/spike`.*
