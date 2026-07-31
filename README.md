# Distractor Analysis Writer

## Features

- Reviews MCQ options for plausibility and misconception value.
- Separates teachable errors from trick or ambiguous wording.
- Uses response data when supplied; never invents rates.
- Drafts revised distractors tied to real learning errors.

## Install

```bash
npx skills add <github-user>/<repo> --skill distractor-analysis-writer
```

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `evidence` | item-only · item+data | `item-only` |
| `focus` | plausibility · misconception · full | `full` |

中文：[完整中文说明](./README.zh.md)

## Limits

Do not invent option statistics. Trick wording is not a valid difficulty strategy.

## Demo

See [examples/01.md](./examples/01.md).

## License

MIT. See [LICENSE](./LICENSE).
