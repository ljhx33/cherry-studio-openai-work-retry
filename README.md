# Cherry Studio OpenAI Work retry

Historical source patch for **Cherry Studio v2.1.10**. It adds bounded retry for temporary OpenAI token-rate limits in Work agent requests directed to `api.openai.com`.

- Retries explicit `rate_limit_exceeded` HTTP 429 responses before streaming begins, honoring `Retry-After` within the retry budget. It allows up to three retries, 30 seconds per delay and 60 seconds total wait.
- Stops on credential or quota errors, an unrecognized 429, cancellation, or a request body that cannot be replayed. Retrying the model request keeps tool execution outside the retry loop.

## Apply

Use a clean checkout of [Cherry Studio v2.1.10](https://github.com/CherryHQ/cherry-studio/tree/v2.1.10) at commit `c60cd41a66d50920d75950fe3ed614c23bdeacca`. Run these commands in the source directory. Use the absolute path to your downloaded patch.

```sh
PATCH=/absolute/path/to/cherry-studio-v2.1.10-openai-agent-retry.patch
git apply --check "$PATCH"
git apply "$PATCH"
```

Build or package the application using the [upstream build instructions](https://github.com/CherryHQ/cherry-studio/tree/v2.1.10#readme). To remove the change, run `git apply --reverse --check "$PATCH"` and then `git apply --reverse "$PATCH"`, then rebuild.

The published patch passes `git apply --check` against the seven touched paths in the official tag. Development tests used simulated responses. This historical patch has no verified production installation or compatibility with later versions.

## 中文

2.1.10 历史源码补丁，给「工作」里直连 OpenAI 的临时限流加有限重试。等待过长、余额不足、鉴权失败或用户取消时会结束。适合复用实现思路，升级到新版需要重新适配。

## License

This unofficial patch follows Cherry Studio’s GNU Affero General Public License v3.0. See [LICENSE](LICENSE) and the [upstream license](https://github.com/CherryHQ/cherry-studio/blob/v2.1.10/LICENSE).
