# Open Equipment Inspection · 设备点巡检

A small offline inspection log in Chinese and Indonesian. Adapted from a maintenance workflow for teams that share equipment across shifts.

## Quick start

Download index.html and open it in a browser that allows local storage. No account, server or build step is needed. For a stable storage origin, run `python -m http.server 8000 --bind 127.0.0.1` in this folder and visit http://127.0.0.1:8000/?device=P-01. Change the device parameter for each equipment label.

## 使用方法

1. 输入设备编号、巡检人，选择班次。
2. 逐项检查油位、泄漏、异响和温度。选异常时必须填写说明。
3. 保存后查看历史记录，定期导出 JSON。可修改 index.html 的 labels 数组调整项目。

## Data and limits

Records stay in browser local storage in plain text. Moving the file, changing browsers or clearing site data can make records unavailable. Export before changes. Do not use shared devices for sensitive records. No server sync, authentication, automatic alarms or import. Follow local inspection procedures.

## Contributing

Try a sample device and open an issue with anonymized steps. Translation fixes and tests are welcome. Do not post workplace data.

MIT License
