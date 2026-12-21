# Autocast

Autocast is an AI forecasting agent by Metaculus. Ask any question about the future. Independent forecasters research it and return a calibrated probability with the reasoning behind it.

Your assistant knows the decision you're making. It helps frame the question, asks sharper clarifying questions, and can research first. It runs the forecast in the background, tells you when it's ready, and walks through the reasoning with you. It also notices when a forecast would help, and suggests one.

Questions are private by default. Share one with a link when you choose.

Built on forecasting infrastructure with a public, scored track record.

## Examples

- "Will it rain on our wedding day next month? We're deciding whether to rent a tent."
- "What are the chances our permit clears before construction season?"
- "We're deciding whether to renew the lease. How likely is it that our headcount doubles within 18 months?"

## What this plugin contains

- **The Autocast connector**, a remote MCP server at
  `https://autocast.metaculus.com/mcp`. You sign in to Autocast the first time
  you connect it, which also creates your account.
- **The autocast-forecasting skill**, which tells your assistant when to offer
  a forecast and how to run one.

Nothing runs on your computer. Your assistant sends Autocast the questions you
choose to forecast and the context needed to draft them. Drafting and reading
results are free. Each forecast is charged to your Autocast balance, and your
assistant shows you the final question and asks before it submits.

## Saved the skill before?

If you added the autocast-forecasting skill on its own earlier, from
autocast.metaculus.com/connect, remove that copy now. Otherwise your assistant
has two versions of the same skill.

## Support

autocast@metaculus.com. [Privacy policy](https://www.metaculus.com/privacy-policy/)
and [terms of use](https://www.metaculus.com/terms-of-use/) are Metaculus's.

## License

BSD 2-Clause. The Autocast and Metaculus names and logos are not covered by it.
