# AI Value Finder

A static page that ranks GPT, Claude and Gemini models by intelligence and cost per task, with search, filters, sorting and a chart.

The data is not in this repo, because the source does not allow it to be republished. Open `index.html` and choose a `data.json` file:

```json
{"source": "Where the data is from", "asOf": "2026-01-31", "models": [
  {"name": "Model name", "effort": "medium", "family": "GPT", "iq": 50, "cost": 0.4, "time": 200, "inp": 2, "out": 10}
]}
```

`family` is `GPT`, `Claude` or `Gemini`. `cost` is US dollars per task and `time` is seconds per task. The file stays in your browser.
