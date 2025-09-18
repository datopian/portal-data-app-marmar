---
title: Accelerating into the Future - Space exploration
toc: false
---

# Accelerating into the Future 🚀

Space exploration has accelerated dramatically over the decades. This dashboard tells the story of how the number of launches has ramped up—from the modest beginnings in the 1960s to the ambitious projections for the coming decades.

## Launch Frequency Over the Decades

The chart below highlights the growth in the number of space launches by decade. Notice the steady climb from early days to our modern era.

```js
const launchData = [
  { decade: "1960s", launches: 3 },
  { decade: "1970s", launches: 5 },
  { decade: "1980s", launches: 10 },
  { decade: "1990s", launches: 15 },
  { decade: "2000s", launches: 20 },
  { decade: "2010s", launches: 25 },
  { decade: "2020s", launches: 40 },
  { decade: "2030s", launches: 60 },
];

const colorScale = Plot.scale({
  color: {
    type: "ordinal",
    domain: launchData.map((d) => d.decade),
    range: [
      "#1f77b4",
      "#ff7f0e",
      "#2ca02c",
      "#d62728",
      "#9467bd",
      "#8c564b",
      "#e377c2",
      "#7f7f7f",
    ],
  },
});

function decadeLaunchChart(data, { width } = {}) {
  return Plot.plot({
    title: "Launch Frequency Over the Decades",
    width,
    height: 300,
    x: { label: "Decade" },
    y: { label: "Number of Launches", grid: true },
    marks: [
      Plot.barY(data, {
        x: "decade",
        y: "launches",
        fill: "decade",
        tip: true,
        title: (d) => `${d.decade}: ${d.launches} launches`,
      }),
      Plot.ruleY([0]),
    ],
    color: colorScale,
    marginTop: 30,
  });
}
```

<div class="grid grid-cols-1">
  <div class="card">
    ${resize((width) => decadeLaunchChart(launchData, {width}))}
  </div>
</div>

## Future Projections

Looking ahead, an optimistic scenario based on technological advances and expanded commercial investments suggests that launch frequencies will continue to rise. The following visualization projects future launch numbers.

```js
const futureData = [
  { year: 2020, launches: 40 },
  { year: 2025, launches: 50 },
  { year: 2030, launches: 60 },
  { year: 2035, launches: 75 },
  { year: 2040, launches: 90 },
];

function futureProjectionChart(data, { width } = {}) {
  return Plot.plot({
    title: "Future Projection of Space Launches",
    width,
    height: 300,
    x: { label: "Year", nice: true },
    y: { label: "Projected Launches", grid: true },
    marks: [
      Plot.line(data, {
        x: "year",
        y: "launches",
        stroke: "#2ca02c",
        strokeWidth: 2,
        title: (d) => `${d.year}: ${d.launches} launches`,
      }),
      Plot.dot(data, {
        x: "year",
        y: "launches",
        fill: "#2ca02c",
        r: 4,
        title: (d) => `${d.year}: ${d.launches} launches`,
      }),
      Plot.ruleY([0]),
    ],
    marginTop: 30,
  });
}
```

<div class="grid grid-cols-1">
  <div class="card">
    ${resize((width) => futureProjectionChart(futureData, {width}))}
  </div>
</div>

## Story Summary

Over the decades, we have seen a modest beginning in the 1960s evolve into a period of rapid growth. With the rise of commercial space travel and technological breakthroughs, the future looks even more promising. This dashboard encapsulates that evolution—from historical launch data to an optimistic look at what's ahead.

Data source: Derived from historical trends and speculative projections.

Explore further to dive deeper into the milestones and technological advances that are shaping the future of space exploration!
