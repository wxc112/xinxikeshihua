# VSCF JSON 提示词结构

> 整理自[原始资料](./原始资料/AI视觉风格克隆体系说明文档_VSCF.md)第三、四、五节。

## 一、基本观点

> JSON 不是关键词堆积，而是视觉规则的数据化表达。

## 二、JSON 模板（原文）

```json
{
  "task_type": "visual_style_cloning",
  "style_name": "",
  "format": {},
  "style_identity": {},
  "color_system": {},
  "lighting_system": {},
  "composition_system": {},
  "scale_system": {},
  "painting_language": {},
  "material_system": {},
  "subject_system": {},
  "anchor_system": {},
  "tension_system": {},
  "negative_prompt": []
}
```

> 注：原文模板列出 13 系统中的 10 个字段（缺 edge_system、finish_control、information_density）；本库照录原文，不擅自补字段。实际使用时可按需要扩展，但须自行记录扩展依据。

## 三、主要字段说明（原文）

| 字段 | 定义／控制内容 |
|---|---|
| `format` | 比例、横竖版、单图形式 |
| `style_identity` | 艺术来源、风格类别、表现媒介 |
| `color_system` | 主色、辅色、强调色、色彩比例 |
| `lighting_system` | 光线类型、对比度、环境反射 |
| `composition_system` | 构图方式、留白、主体位置 |
| `scale_system` | 环境比例、主体比例 |
| `painting_language` | 笔触、边缘、完成度 |
| `subject_system` | 核心对象、外观、材质、动作 |
| `anchor_system` | 一级视觉中心、二级结构、三级细节 |
| `tension_system` | 视觉冲突关系 |

## 四、JSON 生成流程（原文六步）

1. **分析原始图像**——提取色彩、构图、光线、主体、材质。
2. **建立 13 系统模型**。
3. **提取不可改变基因**。
4. **设置可变化变量**：
   - 固定：视觉逻辑；
   - 变化：主题、主体、场景。
5. **输出 JSON 提示词**。
6. **根据 13 系统逐项修正**。

## 五、与信息图形工作的接口

- 本结构用于**风格迁移**时，可把"不可变基因"理解为风格定义句 + 色彩/光线/张力等系统参数，把"可变变量"理解为主题与数据内容。
- 迁移到信息图形时，数据字段与主归属由 [01 五类数据逻辑](../README.md#唯一的基础类型学五种组织逻辑) 决定，**不得**由风格提示词决定；风格只影响视觉表现层。
