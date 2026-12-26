# AI Value Finder

A static page that ranks AI models from every provider in your data file by intelligence and cost per task, with search, filters, sorting and a chart.

The data is not in this repo, because the source does not allow it to be republished. Open `index.html` and choose a `data.json` file:

```json
{"source": "Where the data is from", "asOf": "2026-01-31", "models": [
  {"name": "Model name", "effort": "medium", "family": "OpenAI", "iq": 50, "cost": 0.4, "time": 200, "inp": 2, "out": 10}
]}
```

`family` is the model provider, such as `OpenAI`, `Anthropic` or `Meta`. `cost` is US dollars per task, or `null` if it is not known, and `time` is seconds per task. The file stays in your browser.
