# Content pack schema

Mirror of the Stage 1 layout. Bind a directory or import a zip of this shape onto a tech stack in **内容包管理**.

## Layout

```
pack-root/
  manifest.json          # optional index
  stage1.json            # or any *.json named in manifest
  library/
    {nodeId}.md          # optional prose per node
```

Zip archives may wrap a single top-level folder; the importer strips that root automatically.

## `manifest.json`

```json
{
  "contentPackVersion": "v1.0",
  "packs": [
    { "id": "vue-stage1", "file": "stage1.json", "stage": 1, "domain": "vue3-quickstart", "stack": "vue" }
  ]
}
```

## Entry JSON

Required: `contentPackVersion`, `domain`, `stage`, `domains`, `stages`, `nodes`, `checkpoints`.
See repo `content/PACK_SCHEMA.md` for field details.
