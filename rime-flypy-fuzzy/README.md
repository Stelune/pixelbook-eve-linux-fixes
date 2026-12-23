# 雾凇拼音（rime-ice）小鹤双拼持久化模糊音配置（z/c/s）

## 为什么直接改配置过一段时间就会失效？

在 Arch Linux 中使用 `fcitx5-rime` + `rime-ice-double-pinyin-flypy-git` 时：

- 方案本体位于 `/usr/share/rime-data/double_pinyin_flypy.schema.yaml`，每次 `pacman` / `paru` 更新软件包都会直接覆盖。
- 编译产物位于 `~/.local/share/fcitx5/rime/build/`，每次点击“重新部署”也会被重建覆盖。

正确做法是在用户配置目录 `~/.local/share/fcitx5/rime/` 下创建 **`double_pinyin_flypy.custom.yaml`** 补丁文件。

## 为什么不能直接照抄全拼的 `derive/^([zcs])h/$1/`？

在 `double_pinyin_flypy.schema.yaml` 的 `speller/algebra` 末尾，小鹤双拼已经把翘舌声母映射为单字母键位：

- `zh` → `v`
- `ch` → `i`
- `sh` → `u`

因此通过 `speller/algebra/+:` 在末尾追加规则时，应直接对行首（声母位）的 `^v`/`^z`、`^i`/`^c`、`^u`/`^s` 做双向派生，既不覆盖上游规则，也完全兼容未来软件包更新。

## 使用方法

1. 复制本目录下的 [`double_pinyin_flypy.custom.yaml`](./double_pinyin_flypy.custom.yaml) 到 Rime 用户目录：

```bash
cp double_pinyin_flypy.custom.yaml ~/.local/share/fcitx5/rime/
```

2. 触发重新部署使其生效：
   - 右键点击状态栏输入法图标 → **重新部署**；或
   - 终端执行：
     ```bash
     rime_deployer --build ~/.local/share/fcitx5/rime /usr/share/rime-data ~/.local/share/fcitx5/rime/build
     fcitx5-remote -r
     ```

3. 验证：输入 `zi`/`vi`（知/自）、`ci`/`ii`（吃/次）、`si`/`ui`（是/四）、`zh`/`vh`（张/脏）均可互通匹配。
