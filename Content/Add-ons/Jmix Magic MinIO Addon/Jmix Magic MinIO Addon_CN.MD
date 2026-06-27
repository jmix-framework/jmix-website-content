# Jmix Magic MinIO Addon
# Jmix Magic MinIO 插件

A comprehensive MinIO file storage add-on for Jmix 2.x with a full-featured file browser UI.
一个为 Jmix 2.x 提供完整文件浏览器界面的 MinIO 文件存储插件。

## Overview
## 概述

The Jmix Magic MinIO Addon provides a complete file management solution for Jmix applications using MinIO object storage. It features a built-in file browser interface with tree-view navigation, file preview, upload/download capabilities, and batch operations.
Jmix Magic MinIO 插件为使用 MinIO 对象存储的 Jmix 应用程序提供了完整的文件管理解决方案。它具有内置的文件浏览器界面，支持树形导航、文件预览、上传下载和批量操作。

## Features
## 功能特性

- **Bucket Management**: Create, delete, and rename buckets
- **Bucket 管理**：创建、删除、重命名 Bucket

- **File Browsing**: Tree-structured lazy-loading file browser
- **文件浏览**：树形结构懒加载浏览文件

- **File Preview**: Inline preview for text/images, native browser preview for PDF/audio/video
- **文件预览**：文本/图片内联预览，PDF/音视频用浏览器原生预览

- **File Upload**: Single file and folder upload with directory structure preservation
- **文件上传**：支持单文件和文件夹上传，保留目录结构

- **File Download**: Single file download and multi-file ZIP download
- **文件下载**：单文件下载和多文件 ZIP 打包下载

- **Search**: Cursor-based pagination search with keyword highlighting
- **搜索功能**：游标分页懒加载搜索，关键字高亮

- **Batch Operations**: Batch delete, Shift range selection, right-click context menu
- **批量操作**：批量删除、Shift 范围选择、右键菜单

- **i18n Support**: Built-in Chinese and English localization
- **国际化支持**：内置中英文双语支持

## Installation
## 安装

Add the following dependency to your `build.gradle`:
在 `build.gradle` 中添加以下依赖：

```groovy
implementation 'io.github.justwezzz:jmix-magic-addons-minio-starter:0.0.1'
```

## Configuration
## 配置

Configure MinIO connection in `application.properties`:
在 `application.properties` 中配置 MinIO 连接：

```properties
magic.minio.endpoint=http://localhost:9000
magic.minio.access-key=minioadmin
magic.minio.secret-key=minioadmin
```

## Links
## 链接

- [GitHub Repository](https://github.com/justwezzz/jmix-magic-minio-addon)
- [Maven Central](https://central.sonatype.com/artifact/io.github.justwezzz/jmix-magic-addons-minio-starter)