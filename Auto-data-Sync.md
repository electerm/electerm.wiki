# Auto Sync Feature

- [English](#english)
- [中文](#中文)

---

## English

The Auto Sync feature in the Data Sync panel allows you to automatically synchronize your data (bookmarks, themes, quick commands, etc.) to/from a sync server.

### How to Use

1. Enable the Auto Sync switch in the Data Sync panel
2. Configure the sync options:
   - **Sync Interval**: Choose when to sync
     - `On Change`: Syncs immediately when any data changes (default)
     - `5/10/15/30 minutes`: Syncs at the specified interval
     - `1/2/6/12/24 hours`: Syncs hourly or daily
   - **Sync Direction**: Choose sync direction
     - `Upload`: Upload local data to sync server (default)
     - `Download`: Download data from sync server to local

### Default Behavior

By default, when Auto Sync is enabled:
- Sync Interval is set to `On Change` (0)
- Sync Direction is set to `Upload`
- Any data change (add/edit/delete bookmarks, themes, quick commands, etc.) will trigger an automatic upload to the sync server

### Use Cases

- **On Change + Upload**: Best for single-device use - changes are uploaded immediately
- **Interval + Upload**: Batch uploads at scheduled times - good for saving bandwidth
- **On Change + Download**: Auto-download when remote data changes - good for multi-device sync
- **Interval + Download**: Periodic download - good for backup recovery

---

## 中文

数据同步面板中的自动同步功能可以自动将您的数据（书签、主题、快速命令等）同步到/从同步服务器。

### 使用方法

1. 在数据同步面板中启用自动同步开关
2. 配置同步选项：
   - **同步间隔**：选择何时同步
     - `数据变更时`：数据有任何变化时立即同步（默认）
     - `5/10/15/30 分钟`：按指定间隔同步
     - `1/2/6/12/24 小时`：每小时或每天同步
   - **同步方向**：选择同步方向
     - `上传`：将本地数据上传到同步服务器（默认）
     - `下载`：从同步服务器下载数据到本地

### 默认行为

默认情况下，启用自动同步时：
- 同步间隔设置为 `数据变更时` (0)
- 同步方向设置为 `上传`
- 任何数据变化（添加/编辑/删除书签、主题、快速命令等）都会触发自动上传到同步服务器

### 使用场景

- **数据变更时 + 上传**：最适合单设备使用 - 更改后立即上传
- **定时 + 上传**：按计划时间批量上传 - 节省带宽
- **数据变更 + 下载**：远程数据变化时自动下载 - 适合多设备同步
- **定时 + 下载**：定期下载 - 适合备份恢复
