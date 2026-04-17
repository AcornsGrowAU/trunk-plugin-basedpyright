# trunk-plugin-basedpyright

A [Trunk](https://trunk.io) plugin for [basedpyright](https://github.com/DetachHead/basedpyright), a fork of pyright with additional features and stricter defaults.

## Usage

Add this plugin source to your `.trunk/trunk.yaml`:

```yaml
plugins:
    sources:
        - id: trunk
          ref: v1.7.6
          uri: https://github.com/trunk-io/plugins
        - id: basedpyright
          uri: https://github.com/AcornsGrowAU/trunk-plugin-basedpyright
          ref: v0.1.0

lint:
    enabled:
        - basedpyright@1.39.1
```

## Configuration

basedpyright uses `pyrightconfig.json` or `[tool.basedpyright]` in `pyproject.toml`. See the [basedpyright docs](https://docs.basedpyright.com/) for configuration options.

## How it works

The plugin runs `basedpyright --outputjson` and converts the JSON output to SARIF format, which trunk understands natively.
