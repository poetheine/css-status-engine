# css-status-engine

> CSS selectors are query statements. CSS declarations are UI data.  
> This is not a metaphor — it is an architecture.

**css-status-engine** is a schema-driven approach to real-time status visualization, where device and system states are expressed as `data-*` attributes and rendered entirely through CSS selector logic — without JavaScript-driven DOM manipulation.

Built by [Poetheine](https://github.com/poetheine).

---

## The Core Idea

A CSS selector is structurally identical to a database `WHERE` clause:

```sql
-- SQL
SELECT * FROM devices WHERE signal_age = 'timeout' AND priority = 'critical';
```

```css
/* CSS Status Engine */
[data-signal-age="timeout"][data-priority="critical"] {
  animation: pulse 0.5s infinite;
  border: 2px solid red;
}
```

Same logic. Different syntax. The CSS cascade is your priority engine.

---

## Why CSS, Not JavaScript?

| | JS-driven DOM update | CSS Status Engine |
|---|---|---|
| Rendering | CPU → JS → DOM → Paint | GPU-accelerated directly |
| State logic | Imperative (`if/else`) | Declarative (selector composition) |
| Complexity | Grows with state count | Stays flat via cascade |
| Source of truth | JS state object | `data-*` attribute on element |

When state changes, update one `data-*` attribute. CSS handles the rest.

---

## Signal State Vocabulary

### Freshness (signal timing)

```css
[data-signal-age="fresh"]    { color: var(--status-ok); }
[data-signal-age="stale"]    { color: var(--status-warn); }
[data-signal-age="timeout"]  { color: var(--status-critical); }
[data-signal-age="dead"]     { opacity: 0.3; pointer-events: none; }
```

### Value State (signal content)

```css
[data-value-state="normal"]   { /* baseline */ }
[data-value-state="warning"]  { background: var(--status-warn-bg); }
[data-value-state="critical"] { background: var(--status-critical-bg); }
[data-value-state="frozen"]   { outline: 2px dashed orange; } /* value not changing */
```

### Compound Conditions (cascade as priority logic)

```css
/* Stale + high load = elevated warning */
[data-signal-age="stale"][data-load="high"] {
  border: 2px solid orange;
}

/* Timeout + critical priority = urgent alert */
[data-signal-age="timeout"][data-priority="critical"] {
  animation: pulse 0.5s infinite;
}

/* Zone-scoped status */
[data-zone="A"] [data-signal-age="timeout"] {
  background: rgba(255, 0, 0, 0.08);
}
```

### Three Types of Anomaly

```css
/* Type 1: Value anomaly */
[data-value-state="critical"] { color: red; }

/* Type 2: Timing anomaly (delayed or irregular) */
[data-signal-rhythm="irregular"] { border-style: dashed; }

/* Type 3: Signal absence (timeout) */
[data-signal-age="timeout"] { animation: fade-pulse 1s infinite; }
```

---

## Minimal HTML Structure

```html
<div
  data-device="sensor-01"
  data-signal-age="fresh"
  data-value-state="normal"
  data-priority="standard"
  data-zone="A"
>
  Sensor 01
</div>
```

State updates require only:

```js
// The only JS you need
element.dataset.signalAge = 'timeout';
element.dataset.valueState = 'critical';
```

CSS handles all visual consequences.

---

## CSS Custom Properties (Theme)

```css
:root {
  --status-ok:           #4bd28f;
  --status-warn:         #ffaa00;
  --status-critical:     #ff4d4d;
  --status-ok-bg:        rgba(75, 210, 143, 0.1);
  --status-warn-bg:      rgba(255, 170, 0, 0.1);
  --status-critical-bg:  rgba(255, 77, 77, 0.1);
}
```

---

## Relationship to MQTT and Physical AI

css-status-engine is a **client-side presentation layer**.  
It does not replace MQTT or any transport protocol.

```
[Device] → MQTT (QoS 2) → [Server] → data-* attributes → [CSS Status Engine] → [Display]
```

- MQTT handles **reliable delivery**
- css-status-engine handles **reliable visualization**

As physical AI systems (robots, IoT fleets, edge devices) proliferate, the gap between data transmission and human-readable status display widens. css-status-engine is designed to close that gap — without framework dependencies, without heavy JS runtimes.

---

## Roadmap

- [ ] Core vocabulary specification (`data-*` attribute schema)
- [ ] Reference stylesheet (`css-status-engine.css`)
- [ ] FieldSchema integration (coming soon)
- [ ] Dashboard demo (IoT device grid)
- [ ] MQTT bridge example (WebSocket → `data-*` updates)

---

## License

MIT © [Poetheine](https://github.com/poetheine)  
Copyright (c) 2026 공인식 (Enchic Gong)