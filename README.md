# Eye Clinic Simulator

[Open the simulator](https://yangtcai.github.io/eye-clinic-simulator/) · [English](https://yangtcai.github.io/eye-clinic-simulator/?lang=en) · [中文](https://yangtcai.github.io/eye-clinic-simulator/?lang=zh)

Explore how arrival patterns, exam times, equipment capacity and patient routes affect queues in an outpatient eye clinic. The simulator runs in a browser. Download `index.html` for offline use. The file includes the application code, example floor plan, assets and import tools.

## Try a capacity change

1. Open **Equipment & timing** and select **Visual acuity**.
2. Change the number of parallel units from one to two. Save your change.
3. Choose **Compare locations** below the plan to see how the wait and peak queue change at each station. Select **Apply & run** to replay the new day.
4. Click a patient for their timeline. Open **Peak analysis** for 15-minute arrivals, simultaneous occupancy and queue peaks. Export the results as CSV.

Choose **中文** or **English** in the header to switch language without resetting playback, edited routes or patient counts. The standard URL opens in English. The language-specific links above set the opening language.

## Design a scenario

- Upload a DWG, text DXF, PDF or image and calibrate the scale using two known points. The example CAD drawing retains its original annotations.
- Add a station, set a fixed or triangular service time and assign equipment capacity. Use the same station on multiple routes to share a queue.
- Add or copy a route, reorder stops, change routing weights and drag bends. Check the walking paths on the plan, especially after adding stops.
- Add patients to a chosen route at the current time or temporarily add staff. Export a project JSON before leaving the page to save your work.

The example uses 20,000 annual visits over 250 clinic days. Its 80-visit day is a scenario based on assumed inputs. Service uses first-come, first-served queues and reserves a unit when a patient is called. The exit via the café to the courtyard is illustrative. The model does not simulate collision avoidance. Check the assumptions against observations before using results for planning.

Imported drawings and projects are processed locally. The example drawing is included in the public application. See [third-party notices](THIRD_PARTY_NOTICES.txt) for the bundled import components.

## 中文使用说明

默认显示英文，点右上角「中文」切换。可以上传图纸、调整检查时长和并行台数、增删动线与患者。在「各点对比」查看调整前后的排队变化，点「应用并仿真」重新计算当天。关闭前请在「方案」中导出 JSON。

示例按年 2 万诊次、250 个开诊日模拟一天。时长和分流比例是假设值，实际庭院出口仍需核实。自行导入的图纸和方案仅在浏览器本地处理。
