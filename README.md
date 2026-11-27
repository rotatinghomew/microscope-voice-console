# 显微操作台的声控身份与装载联动

显微室的控制台、拾音通道、台架和相机各自记录直接观察到的事实。这里保存本机联调使用的合成日志。

## 联调资料

`inputs/` 中每份 JSON 以该来源自己的记录编号为键。记录编号作用于对应来源，检测时可同时查询原始编号与业务引用。相关内容均为合成，回环只读来源用于本机开发。

- `console.json`。主体和岗位从人员台取得。登录证明由本机身份端验证，控制台与拾音通道编号都只在当前实验室内唯一。控制与值守是不同的岗位授权，分别列出仪器。 channels 是设施认可的端口关联；TTL 从开始绑定或发起确认计。confirm-x 来自实际操作意图观测，设备端不据此替任何人认定已经受理。
- `speech.json`。一条拾音观察包含通道、候选动作及识别质量。候选动作的位移是相对量，单位为微米。candidate 尚未经设备或人员批准。
- `instrument.json`。各仪器独立报告装载号、装载代次、位置、许可区间与状态序号。轴位置和区间使用微米。受理回执、运动结果、停止确认各记录一条观察。停止确认的 fences_new_only 指停止后拒收新动作，既往在途动作结果仍应另查。
- `frames.json`。camera 是设施登记的相机编号。采集登记的 request 只对应一次取样意图。曝光观测提供 observation、相机所见装载、实际视野坐标、内容摘要、曝光秒数 at 及报告秒数 reported_at。坐标与台架数据使用同一基准。
- `bench.json`。每个编号是一段台架记录，bench_run 区分独立演练，at 为相对起点的秒数。位置变化演练从 setup 的登录和初始位置开始。批次中不同来源的 reported_at 或 at 优先于 bench 分组时刻，executed_at 指台架记录的实际动作时刻。确认记录的 shown_revision 与 shown_x_um、shown_y_um 分别是当时显示的位置修订和目标坐标。时间相同代表可并行观察。语音端可以报告多条独立候选，设备的回执只对应当前记录中的 command_ref。

## 运行

使用 CPython 3.11。查看来源或读取一项观测。

```bash
python3 source_reader.py show
python3 source_reader.py show console login-a
python3 source_reader.py serve --port 8172
```

读取端只监听回环地址。使用 `GET /observations` 列出来源，`GET /observations/{source}` 读一份原始资料，`GET /observations/{source}/{record}` 取一项记录。未登记的来源或记录返回 404。通过 `--inputs` 可以连接另一组相同格式的本地资料。

执行资料与联调入口检查。

```bash
python3 -m unittest discover -s tests -v
```
