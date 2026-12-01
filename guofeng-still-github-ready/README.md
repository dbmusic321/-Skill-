# 国风静帧 · Guofeng Still

面向 Codex 的国风生图 Skill。把参考图里的构图、留白、色调和材质转化为可复用的生图提示词，也可以直接生成静帧或局部修改片名。

## 能做什么

- 逐张分析国风参考图的视线动线、标题位置、配色和材质。
- 生成青绿山水、宣纸淡彩或敦煌壁画风格的电影静帧。
- 修改已有画面的毛笔片名，调整字号、出框笔锋和浮雕厚度，并按要求核对画幅尺寸。

## 怎么用

1. 下载 [Skill 压缩包](guofeng-still-skill.zip) 并解压。
2. 将完整的 `guofeng-still` 文件夹放到项目的 `.agents/skills/` 目录。如果希望跨项目使用，可放到用户目录的 `~/.agents/skills/`。
3. 在 Codex 中用 `$guofeng-still` 调用。需要生成或修改图片时，请在支持图像生成的会话中使用。

可以直接输入下面的请求。

```text
$guofeng-still 参考包内图谱，生成一张敦煌国风竖幅静帧，画面里有九色鹿、飞天、莫高窟、鸣沙山和月牙泉。
```

```text
$guofeng-still 修改我上传的莫高窟静帧。将「万佛国度」放大为旧金浮雕毛笔片名，首尾飞白冲出画框，保持原图尺寸。
```

## 效果示例

| 敦煌·鹿鸣月泉 | 万佛国度·立体片名 |
| --- | --- |
| [<img src="examples/dunhuang.png" width="280" alt="九色鹿、飞天、莫高窟、鸣沙山和月牙泉">](examples/dunhuang.png) | [<img src="examples/mogao-title.png" width="280" alt="莫高窟内执灯作画的画师与立体金色毛笔片名">](examples/mogao-title.png) |
| 暖宣纸、矿物色与右上留白 | 油灯照亮壁画，金色笔锋冲出左右边缘 |

包内的 [五张参考图与分析](guofeng-still/references/style-atlas.md) 和 [敦煌案例](guofeng-still/references/dunhuang.md) 可用于改写提示词。示例为实际生成的静帧。参考图保留原有标识。
