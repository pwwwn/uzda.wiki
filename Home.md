# Uzda

Full documentation: [pwwwn.github.io/uzda](https://pwwwn.github.io/uzda/) · [Russian version](https://pwwwn.github.io/uzda/ru/)

Welcome to the Uzda wiki. Uzda is an agent runtime and harness router. It reads YAML harness manifests, calls OpenAI-compatible model APIs, executes declared command and native HTTP tools, and records execution traces.

Uzda does not train models, alter model weights, or read weight files. It is pre-release; documented interfaces describe the current source tree and are not a compatibility promise.

## Pages

- [[Overview]] — concepts and runtime flow
- [[Quickstart]] — build, validate, and run a harness
- [[Harness-Manifest]] — manifest structure and features
- [[CLI-and-Chat]] — command-line usage and interactive chat
- [[HTTP-API]] — session API, router, and passthrough mode
- [[MCP]] — inbound MCP transports and implementation limits
- [[Traces-and-Debugging]] — trace files, replay, and request inspection
- [[Security]] — tool execution boundaries and operational cautions
- [[Examples]] — included examples
- [[Development]] — checks, release status, and contribution workflow

## Related projects

Uzda is developed alongside independent projects: [Ryskat](https://github.com/pwwwn/ryskat) evaluates harness candidates, [Zhereb](https://github.com/pwwwn/zhereb) builds artifacts from declared sources, and [Manezh](https://github.com/pwwwn/manezh) is for observability. Uzda does not link their code.

## License

MIT. See the [LICENSE](https://github.com/pwwwn/uzda/blob/main/LICENSE) file in the source repository.
