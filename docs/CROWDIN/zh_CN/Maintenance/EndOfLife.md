# 版本终止日期

即使您当前的 AAPS 系统完全按照您喜欢的方式工作，升级仍然是值得的。原因是：新版本带来安全修复和错误修正，您可能直到出问题时才会注意到它们；新版本与新的手机操作系统版本、CGM 应用、泵固件和 Nightscout 的变化保持兼容；新版本加入了经过更大社区测试的算法改进和新功能；并且可以确保您使用的版本仍然受到支持，别人也真正能够帮助您排除故障。一些以前的 AAPS 版本特意没有设置到期日期，这样它们可以在较旧的 Android 版本上继续工作。因此，没有到期警告并不表示您的版本仍然是最新的或仍然受到支持。

每个 AAPS 版本都可以有一个终止日期。在此日期之后，AAPS 可能会[限制闭环](#version-enforcement)。 AAPS 会在版本到期之前提醒您。请计划在终止日期之前更新，并按照[更新指南](UpdateToNewVersion.md)操作。

## 如何使用本页

1. In AAPS, open the **menu** (☰) at the top left and choose **About**. 您会在那里看到您的 AAPS 版本。
2. 在下面的第一个表格中找到相同的版本。查看它旁边的终止日期。日期的格式为**年-月-日**。例如，`2026-10-30` 表示 2026 年 10 月 30 日。
3. 更新前，请查看[发布说明](ReleaseNotes.md)和[更新指南](UpdateToNewVersion.md)。您可以使用的版本还取决于您手机的 Android 版本。

表格中并没有列出每个 AAPS 版本的终止日期。如果您的版本不在表格中，可能是它的终止日期还没有确定。这并不表示它会永远受到支持。

## AAPS 版本终止日期

<div id="aaps-eol-status" role="status" aria-live="polite">正在加载 AAPS 版本数据……</div>
<noscript>
  请开启 JavaScript 以查看表格。
</noscript>

<div id="aaps-eol-versions" class="wy-table-responsive" hidden>
  <table>
    <thead><tr><th scope="col">AAPS 版本</th><th scope="col">终止日期</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

## Android API 级别

Android 为每个系统版本分配一个 **API 级别**，这是应用使用的一个数字。例如，API 级别 30 就是 Android 11。下表使用的是 AAPS 版本数据中的 API 级别。每一行中的 AAPS 版本是为所示 API 级别列出的值。这不是您可以安装的所有版本的完整列表。

To choose an AAPS version for your phone, use the [Android version guidance in the Release Notes](#maintenance-android-version-aaps-version).

<div id="aaps-eol-android" class="wy-table-responsive" hidden>
  <table>
    <thead><tr><th scope="col">Android API 级别</th><th scope="col">列出的 AAPS 版本</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

```{raw} html

<script>
document.addEventListener('DOMContentLoaded', async () => {
  const status = document.getElementById('aaps-eol-status');
  if (!status) return;

  function showRows(id, rows) {
    const container = document.getElementById(id);
    const body = container.querySelector('tbody');
    for (const values of rows) {
      const row = body.insertRow();
      for (const value of values) row.insertCell().textContent = value;
    }
    container.hidden = rows.length === 0;
  }

  try {
    const response = await fetch('https://raw.githubusercontent.com/nightscout/AndroidAPS/refs/heads/versions/definition.json');
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    if (!Array.isArray(data)) throw new Error('Invalid version data');

    const versions = data.filter(entry =>
      entry && typeof entry.version === 'string' &&
      typeof entry.endDate === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(entry.endDate)
    ).sort((a, b) => b.version.localeCompare(a.version, undefined, { numeric: true }));
    const android = data.filter(entry =>
      entry && Number.isInteger(entry.minAndroid) && Number.isInteger(entry.maxAndroid) &&
      typeof entry.supported === 'string' && entry.supported
    ).sort((a, b) => b.minAndroid - a.minAndroid);
    if (!versions.length && !android.length) throw new Error('No version data');

    // Merge neighbouring versions that share an end date and the same x.y.z prefix
    // (for example 3.2.0.0 to 3.2.0.3) into a single row.
    const groups = [];
    for (const entry of versions.slice().reverse()) {
      const prefix = entry.version.split('.').slice(0, 3).join('.');
      const last = groups[groups.length - 1];
      if (last && last.endDate === entry.endDate && last.prefix === prefix) {
        last.versions.push(entry.version);
      } else {
        groups.push({ prefix, endDate: entry.endDate, versions: [entry.version] });
      }
    }
    const label = list => list.length === 1 ? list[0]
      : list.length === 2 ? `${list[0]} and ${list[1]}`
      : `${list[0]} to ${list[list.length - 1]}`;
    showRows('aaps-eol-versions', groups.reverse().map(g => [label(g.versions), g.endDate]));
    showRows('aaps-eol-android', android.map(entry => [
      entry.minAndroid === entry.maxAndroid
        ? String(entry.minAndroid) : `${entry.minAndroid}–${entry.maxAndroid}`,
      entry.supported
    ]));
    status.remove();
  } catch {
    status.textContent = 'Could not load AAPS version data. 请稍后再试。';
  }
});
</script>
```
