# 手绘风封面

将学术公众号文章中选定的核心图重绘成简笔画与手写线稿风格。正文配图默认沿用原图尺寸，指定做封面时按项目画幅适配。图内配色以数据含义与阅读需求为准。

三张封面案例的外层纸底均以 Day 2 Forking 的浅暖白为准，参考取样色为 `#F8F7F2`。制作新封面可直接使用[纸底素材](assets/cover-paper.png)。

## 使用

将仓库内容放入 Codex 的 `~/.codex/skills/scientific-handdrawn-restyle/`，保留 `SKILL.md` 与 `assets/` 的相对位置。把选定的原图发给 Codex，例如「用 scientific-handdrawn-restyle 重绘这张图，作为正文配图，保留原尺寸与数据色标」。具体规则见 [SKILL.md](SKILL.md)。

## 重绘案例

### 三项研究成果

三栏研究成果对比，保留灰色和紫色机器人序列，并用蓝、青、紫突出三组结果。

![SuperMimic、V-JEPA 和 DIAMOND 三项结果的手绘对比图](examples/three-research-results.png)

### 单一元模型

以手绘网格、彩色轨迹和箭头展示训练空间、归纳、查询与条件切片。

![从训练轨迹学习单一响应函数的手绘机制图](examples/meta-model-response.png)

### Day 2 · Forking

并排呈现 N-gram 机制与两种训练阶段的曲线。图中曲线为重绘示意，精确数值请查原始论文图。

![Over-encoding 与数据重放后的训练和验证损失分叉](examples/day2-forking.png)
