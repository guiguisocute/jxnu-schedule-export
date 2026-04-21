# JXNU Schedule Export

一个用于江西师范大学教务系统课表页面的用户脚本。

它可以批量抓取课表，并导出为 `JSON` 和 `CSV`，方便后续整理、分析和二次处理。

![](https://r2.guiguisocute.cloud/PicGo/2026/04/21/97bb3a33c6bb7ed1b95adc2476113990.png)

## 简介

这个脚本主要用来：

1. 在已登录教务系统的前提下批量抓取学生课表。
2. 解析主课表和课程明细。
3. 导出结构化结果，减少手工整理成本。

## 文件

- `jxnu-schedule-export.user.js`：Tampermonkey 用户脚本。

## 使用方式

1. 安装 Tampermonkey。
2. 导入 `jxnu-schedule-export.user.js`。
3. 打开江西师范大学教务课表页面并保持登录。
4. 输入多行学号后执行批量导出。
