# ZAP tools use

---

## Create a new ZAP file

---

- 确保 chrome-sandbox 权限问题, 如果SUID没有生效，在启动 zap 应用就会出错

```
[253724:0812/210604.272751:FATAL:setuid_sandbox_host.cc(158)] The SUID sandbox helper binary was found, but is not configured correctly. Rather than run without sandboxing I'm aborting now. You need to make sure that /mnt/Workspace/Project/matterSDKs/connectedhomeip/.environment/cipd/packages/zap/chrome-sa
ndbox is owned by root and has mode 4755.
Trace/breakpoint trap (core dumped)
```

- 修复方式

```
sudo chown root:root .environment/cipd/packages/zap/chrome-sandbox
sudo chmod 4755 .environment/cipd/packages/zap/chrome-sandbox
```

- 打开 zap GUI 来创建新的 ZAP 文件，并选择 `File -> New Project`，然后选择 `New Project`，在弹出的对话框中选择 `Matter`，然后选择 `Next`，然后选择 `Finish`。

## Generate matter files from ZAP

---

- `scripts/tools/zap/generate.py:122` 默认模板是 `matter-idl-server.json`
- `scripts/tools/zap/generate.py:198` 会把 `.zap` 路径映射成同名 `.matter`

```
./scripts/tools/zap/generate.py --keep-output-dir \
  -m examples/rvc-app/rvc-common/rvc-app.matter \
  examples/rvc-app/rvc-common/rvc-app.zap
```
