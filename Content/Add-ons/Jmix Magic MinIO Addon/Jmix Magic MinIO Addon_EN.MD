# Jmix Magic MinIO Addon

A comprehensive MinIO file storage add-on for Jmix 2.x with a full-featured file browser UI.

## Overview

The Jmix Magic MinIO Addon provides a complete file management solution for Jmix applications using MinIO object storage. It features a built-in file browser interface with tree-view navigation, file preview, upload/download capabilities, and batch operations.

## Features

- **Bucket Management**: Create, delete, and rename buckets
- **File Browsing**: Tree-structured lazy-loading file browser
- **File Preview**: Inline preview for text/images, native browser preview for PDF/audio/video
- **File Upload**: Single file and folder upload with directory structure preservation
- **File Download**: Single file download and multi-file ZIP download
- **Search**: Cursor-based pagination search with keyword highlighting
- **Batch Operations**: Batch delete, Shift range selection, right-click context menu
- **i18n Support**: Built-in Chinese and English localization

## Installation

Add the following dependency to your `build.gradle`:

```groovy
implementation 'io.github.justwezzz:jmix-magic-addons-minio-starter:0.0.1'
```

## Configuration

Configure MinIO connection in `application.properties`:

```properties
magic.minio.endpoint=http://localhost:9000
magic.minio.access-key=minioadmin
magic.minio.secret-key=minioadmin
```

## Links

- [GitHub Repository](https://github.com/justwezzz/jmix-magic-minio-addon)
- [Maven Central](https://central.sonatype.com/artifact/io.github.justwezzz/jmix-magic-addons-minio-starter)