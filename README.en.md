# Owen's DSH Plugins

[简体中文](./README.md) | English

Plugins I made for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). Each plugin has its own repository and is MIT-licensed.

**Online hub → [owenzhao.github.io/dsh-plugins](https://owenzhao.github.io/dsh-plugins/)** · switch 中文 / English at the top right. The plugins' UI follows DSH's Settings → Language.

| Plugin | What it does |
| --- | --- |
| [**@owenzhao_is_here/dsh-composer-enter**](https://github.com/owenzhao/dsh-plugin-composer-enter) | Enter inserts a line break; Cmd/Ctrl+Enter sends. Also blocks the stray IME submissions and keeps multi-paragraph voice dictations whole. |
| [**@owenzhao_is_here/dsh-desktop-notify**](https://github.com/owenzhao/dsh-plugin-desktop-notify) | Desktop notifications for a finished turn, a pending question, an approval or macOS's screen-recording prompt — click one to jump to that reply, and they withdraw once settled. |
| [**@owenzhao_is_here/dsh-minimax-usage**](https://github.com/owenzhao/dsh-plugin-minimax-usage) | Shows the MiniMax 5-hour and weekly quotas next to the composer model name; failed reads retry on their own. |
| [**@owenzhao_is_here/dsh-model-quick-select**](https://github.com/owenzhao/dsh-plugin-model-quick-select) | Replaces the model menu with Pinned and Frequently used sections, remembers reasoning effort per model, includes the shipped agent teamwork switch and model badges, and colors DeepSeek official models by the price period. |
| [**@owenzhao_is_here/dsh-reply-language**](https://github.com/owenzhao/dsh-plugin-reply-language) | Makes the language chosen in Settings govern the model's reply language too; the rule sits at the end of the system prompt and covers progress notes between tool calls, final answers, and the reasoning shown in the Thinking section. |
| [**@owenzhao_is_here/dsh-session-tags**](https://github.com/owenzhao/dsh-plugin-session-tags) | Coloured session tags defined as a named set, synced across windows and devices; a locked tag skips automatic tagging. |

## Install

Open the **Plugins** page in DSH, choose install and enter the package name `@owenzhao_is_here/dsh-composer-enter`. Or use the command line (replace `<profile>` with your profile name):

```sh
dsh plugin --profile <profile> add @owenzhao_is_here/dsh-composer-enter
```

Each plugin's README has its own detailed installation notes.

### Through a plugin index

This repository also publishes a DSH plugin index (format 1):

```text
https://owenzhao.github.io/dsh-plugins/index.json
```

Turn on the experimental **Custom plugin indexes** bundle on the **Plugins** page, then add the URL under **Discover → Add index source**. It lists all six plugins; every version comes from npm.

## License

MIT — see [LICENSE](./LICENSE).
