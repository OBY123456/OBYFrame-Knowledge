# Unity 6 点击中文 Markdown 时 Inspector 报 kDontSaveInEditor 断言

## 适用范围与复现

已在 Windows 的 Unity 6000.0.39f1 编辑器复现。打开 Inspector，在 Project 窗口依次选择多份包含大量不同汉字的 Markdown 文件，让每份文件都显示正文。Console 可能出现包含 `kDontSaveInEditor` 和 `kAllowDontSaveObjectsToBePersistent` 的断言，末行只有 `UnityEngine.GUIUtility:ProcessEvent`。

同一份文档重复点击有时正常。已经缓存的字形可以直接复用，换一批未显示过的汉字更容易触发图集扩页。

## 如何确认原因

查看 `Editor.log` 中同一时刻的完整调用栈。按调用顺序核对以下几个位置。

| 调用位置 | 要确认的现象 |
| --- | --- |
| `GUIStyle.CalcMinMaxWidth` | Inspector 正在计算文本换行和布局。 |
| `FontAsset.TryAddGlyphToAtlas` → `FontAsset.SetupNewAtlasTexture` | 已有图集放不下新字形，TextCore 正在增加纹理页。 |
| `TextEditorResourceManager.AddTextureToAsset` → `AssetDatabase.AddObjectToAsset` | 编辑器尝试把临时图集纹理加入持久化资源，触发保存标记检查。 |

本例中，内置回退字体有 `HideAndDontSave` 标记，`EditorUtility.IsPersistent` 却返回真。该版本的图集回调只检查持久化状态。若调用栈缺少字体扩页相关帧，应先追查实际请求持久化的对象。单凭断言文本无法判定原因。

## 局部处理

1. 在仅供编辑器使用的脚本中处理 `Editor.finishedDefaultHeaderGUI`。只匹配目标文档目录、`.md` 扩展名和内置 `TextAssetInspector`，在首次 `Layout` 绘制正文前设置预览字体。
2. 复制 `ScriptText` 样式，为当前预览实例指定通过 `Font.CreateDynamicFontFromOSFont` 创建的系统中文字体。先验证字体可用并包含中文字形。保持共享样式、导入设置和运行时字体原样。
3. 临时字体使用 `HideFlags.HideAndDontSave`。TextCore 会跨脚本重载缓存字体引用，可用 `SessionState` 保存这一编辑器会话中的字体实例 ID，重载后解析并复用。重载前注销事件，在编辑器退出时清理，避免每次编译都重建图集或出现 `Deleting invalid font reference`。
4. 本例通过反射访问内置预览的 `m_TextStyle`。这是非公开字段，需限定受影响的编辑器版本并检查字段类型。字段缺失或系统字体不可用时保留原生预览。升级后重新检查是否还需要此处理。

## 回归结果与边界

- 修复前，逐份重绘能复现断言。修复后，依次预览 19 份 Markdown，再反向切换并重复打开长文档。确认 Inspector 目标正确、实际使用预期字体，非持久化图集增长到 11 页，未新增同类断言。手动点击复测也通过。
- 另选目录外的普通文本，确认仍使用默认预览。脚本重载后复查字体实例和控制台增量。自动化切换时应等待 Inspector 完成重绘，后台窗口仅改变 `Selection` 可能漏测。
- 此记录只覆盖上述 Windows 编辑器和中文文档预览。其他系统、Unity 补丁版本及不同调用栈需要单独验证。
