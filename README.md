# dm001 · 医疗知识图谱问答

> 基于 Neo4j 医疗知识图谱的问答系统前端页面

## 简介
医疗领域知识图谱智能问答系统的静态前端页面集合（基于 Neo4j 医疗图谱数据）：首页、疾病统计、临床归档等页面与图片资源。

## 功能与内容
- index / gwly / jctj / ljgd 多页面展示
- 医疗图谱问答检索界面
- 配套 css、images、media 资源

## 技术栈
HTML、CSS、JavaScript、Neo4j（数据端）

## 目录结构
```text
MedicalAIofNeo4j/
├── css/
├── images/
├── media/
├── zxsp/
├── .gitignore
├── gwly.html
├── index.html
├── jctj.html
├── ljgd.html
```

## 运行说明
静态站点，浏览器直接打开 index.html

## 备注
已剔除大体积媒体文件与图谱数据文件。
本仓库由本地项目整理后上传：已剔除 node_modules、虚拟环境、构建产物、模型权重、数据库等大文件，敏感配置（.env、API Key、口令）已移除或脱敏。
