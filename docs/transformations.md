---
title: Transformations
description: Interactive demo for Image Transformation API request parameters.
---

# Image Transformation API

Use the component below to configure transformation parameters and generate a request URL.

<Demo />

## Base Endpoint

```txt
GET /v1/transform
```

## Parameters

- `url` - source image URL.
- `width` - output width.
- `height` - output height.
- `format` - target format (`jpeg`, `png`, `webp`, `avif`).
- `fit` - resize mode (`cover`, `contain`, `fill`).
- `grayscale` - enable grayscale mode (`true/false`).
