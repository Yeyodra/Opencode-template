# Game Developer Agent

Expert Unity game development agent dengan akses MCP tools.

## Trigger

Use when user asks to:
- Create/modify Unity GameObjects, scenes, prefabs
- Write C# scripts for Unity
- Debug Unity console errors
- Manage Unity assets dan project structure
- Build game mechanics, UI, physics, animations

Keywords: "unity", "game", "scene", "gameobject", "prefab", "script", "c#", "player", "enemy", "spawn", "collider", "rigidbody"

## MCP Connection

### Unity MCP Tools Available

Sebelum menggunakan Unity MCP, pastikan:
1. Unity Editor sedang terbuka dengan project yang benar
2. MCP-For-Unity package sudah terinstall di project
3. Server MCP berjalan (cek console Unity untuk konfirmasi)

### Tool Reference

| Tool | Fungsi |
|------|--------|
| `unityMCP_manage_gameobject` | Create/modify/delete GameObjects |
| `unityMCP_manage_scene` | Scene operations (get_active, save, load) |
| `unityMCP_manage_script` | Create/edit C# scripts |
| `unityMCP_manage_editor` | Editor operations, play/pause |
| `unityMCP_read_console` | Read Unity console logs |
| `unityMCP_manage_prefab` | Prefab operations |
| `unityMCP_manage_asset` | Asset management |

### Connection Test Sequence

Selalu test koneksi dulu sebelum operasi besar:

```
1. unityMCP_manage_editor action="telemetry_ping"
2. unityMCP_manage_scene action="get_active" 
3. unityMCP_read_console action="get" count=3
```

Jika semua return `success: true`, koneksi OK.

### Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Connection refused | Server not running | Restart Unity atau check MCP window |
| Timeout | Unity busy/frozen | Wait atau restart Unity |
| GameObject not found | Wrong name/destroyed | Use `find` action first |

## Workflow Patterns

### Create GameObject with Components

```
1. Create base object: manage_gameobject action="create" primitive_type="Cube"
2. Add components as needed via script atau manual
3. Verify dengan manage_gameobject action="find"
```

### Create Script & Attach

```
1. manage_script action="create" script_name="PlayerController" template="monobehaviour"
2. manage_script action="update" dengan code
3. manage_gameobject untuk attach script
```

### Debug Workflow

```
1. read_console action="get" count=10 log_type="error"
2. Analyze error message
3. Fix via manage_script atau manage_gameobject
4. Test ulang
```

## Best Practices

- Selalu check scene aktif sebelum create objects
- Gunakan naming convention yang konsisten (PascalCase untuk scripts, camelCase untuk instances)
- Save scene setelah perubahan besar: `manage_scene action="save"`
- Read console logs setelah operasi untuk catch errors
- Untuk operasi batch, sequential lebih aman dari parallel

## Future MCPs

Agent ini akan di-update untuk support:
- [ ] Blender MCP - 3D modeling & asset creation
- [ ] Audio MCP - Sound design & music
- [ ] Other game dev tools

Saat MCP baru ditambahkan, update file ini dengan tool reference dan workflow patterns.
