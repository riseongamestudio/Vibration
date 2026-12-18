# Contributing to Vibration

Follow the RiseOn contribution rules. Use Python 3.11 or newer and run the repository checks before opening a pull request. Preserve asset GUIDs and record changes under the Unreleased section.

```text
python tools/riseon.py check --all --worktree --repository riseongamestudio/Vibration
```

The package targets Unity 6000.7.0f1 and requires Odin Inspector 4.1 with the `ODIN_INSPECTOR_4_1` define. Verify Android and iOS behavior on target devices before release.
