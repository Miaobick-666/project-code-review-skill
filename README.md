# project-code-review

让 Codex 独立审核代码。它会对照需求检查改动，按需分派权限、数据和回归审核，最后在对话中列出问题位置、影响和修复建议。审核过程只读，不改代码。

## 怎么用

先把技能下载到本地。

```sh
git clone https://github.com/Miaobick-666/project-code-review-skill.git project-code-review
```

在待审项目里新开一个 Codex 对话，替换下面的路径和功能描述后直接发送。

```text
请读取 <本地路径>/project-code-review/SKILL.md，审核当前分支相对 main 的改动。
这次新增了订单取消功能，重点检查重复取消是否会重复退款。
```

修复后，在同一对话里说「请复审上次发现的问题，检查修复是否引入了新的回归」即可。

[完整审核规则](SKILL.md) · [技术栈与参考资料](references/index.md) · [第三方资料许可](references/library/LICENSE)
