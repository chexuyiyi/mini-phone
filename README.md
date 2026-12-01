# AI小手机 · 发布包

这是可直接上传到 GitHub 的干净版本：**不含你本地的角色、聊天记录和自定义设置**（这些只存在你自己浏览器里）。别人打开就是初始默认状态。

## 一、目录结构

```
AI小手机-发布包/
├── index.html                # 小手机主程序（唯一需要的网页文件）
└── assets/                  # 默认素材文件夹（把图片按对应名字放进来即可自动读取）
    ├── avatar/               # 我的头像
    ├── frame/                # 头像框（全局）
    ├── bubble/               # 聊天气泡（全局）
    ├── background/           # 各页面背景（全局）
    ├── fx/                   # 点击 / 粒子特效图
    ├── icons/                # 桌面图标皮肤（按图标 go 键命名）
    └── roles/                # 每个角色一个子文件夹（按角色名命名）
```

## 二、素材文件名对照（文件名主干必须一致）

> 图片放进对应文件夹，文件名主干按下面写；**扩展名 png / jpg / jpeg / webp 都可以**，程序会自动识别，不用强求统一格式。缺某张就跳过，不影响其余功能。

### 1. 头像 `assets/avatar/`

| 文件名 | 用途 | 建议 |
| --- | --- | --- |
| `me.png` | 「我」自己的头像 | 正方形，建议 256×256 以上；可 JPG/PNG |

### 2. 头像框 `assets/frame/`（建议透明底 PNG）

| 文件名 | 用途 |
| --- | --- |
| `me.png` | 「我」的头像框 |
| `them.png` | 对方角色的头像框 |

### 3. 聊天气泡 `assets/bubble/`（透明底 PNG 或 SVG 矢量）

| 文件名 | 用途 |
| --- | --- |
| `me.png` / `me.svg` | 我方聊天气泡图 |
| `them.png` / `them.svg` | 对方聊天气泡图 |

> 气泡底图随文字长短被拉伸铺到底盒里：位图（PNG/JPG）拉宽会变形模糊，**想缩放不失真建议用 SVG 矢量气泡**；上传 `.svg` 时程序直接保留矢量源码、不栅格化成位图。SVG 素材要自包含（不引用外部图片）、带 `xmlns`，圆角和装饰放四角、中间留纯色给文字；viewBox 比例尽量接近单行气泡，避免被明显压扁。

### 4. 背景 `assets/background/`（JPG 或 PNG，铺满整屏）

| 文件名 | 用途 |
| --- | --- |
| `lock.jpg` | 锁屏页背景 |
| `home.jpg` | 主页（桌面）背景 |
| `chat.jpg` | 聊天页背景 |
| `messages.jpg` | 消息会话列表页背景 |

### 5. 特效 `assets/fx/`（建议透明底 PNG）

| 文件名 | 用途 |
| --- | --- |
| `tap.png` | 点击界面特效图（特效类型选为「图片」时使用） |
| `particle.png` | 漂浮粒子自定义图片（粒子类型选为「自定义图片」时使用） |

### 6. 桌面图标皮肤 `assets/icons/`（建议透明底 PNG，正方形）

文件名用图标的 go 键（不是中文标题），对应关系如下：

| 文件名 | 对应桌面图标 |
| --- | --- |
| `messages.png` | 消息 |
| `notes.png` | 备忘 |
| `gallery.png` | 相册 |
| `music.png` | 音乐 |
| `persona.png` | 人设卡 |
| `world.png` | 世界书 |
| `themeHub.png` | 设计主题 |
| `api.png` | 接口 |
| `backup.png` | 备份 |
| `settings.png` | 设置 |

> 只放想自定义的图标即可，没放的保留默认图标。

### 7. 每个角色专属素材 `assets/roles/<角色名>/`

有几个角色就在 `roles/` 下建几个子文件夹，**文件夹名和小手机里的角色名完全一致**（中文名、空格都可以，程序会自动转码）。例：

```
assets/roles/
├── 江同学/
│   ├── avatar.png       # 该角色头像（正方形，建议 256×256 以上）
│   ├── frame.png        # 该角色专属头像框（透明底 PNG）
│   ├── bubble.png       # 该角色专属聊天气泡（透明底 PNG）
│   ├── card-bg.jpg      # 名片页背景
│   ├── about-bg.jpg     # 「关于他」二级页背景
│   └── chat-bg.jpg      # 该角色聊天页背景
└── 林学姐/
    └── ...（同上）
```

| 文件名 | 用途 |
| --- | --- |
| `avatar.png` | 角色头像 |
| `frame.png` | 角色专属头像框（透明底 PNG） |
| `card-bg.jpg` | 角色名片页背景 |
| `about-bg.jpg` | 角色「关于他」页背景 |
| `chat-bg.jpg` | 角色聊天页背景 |

> 角色文件夹里缺哪张就跳过哪张，不影响其余图片；头像找不到文件时保留默认首字头像，不会出现裂图。

### 8. 设计主题三专区 `assets/themes/`

App 内「设计主题」入口拆成三个并列专区：卡片一律为**一排两个、纯文字的细长方形**，不带大图预览；每张卡片下方是一排对象标签，可把同一套素材**勾选给多个对象**，再点一次取消；名字后出现 ✓ 表示已勾选给至少一个对象，同一对象后勾的素材覆盖前一张。

- **头像框专区**：列出所有可用头像框（内置主题框 + 本地上传），勾选套给「我」或多个联系人；勾「我」用我方框（frame-me），勾联系人用对方框（frame-them）；
- **聊天气泡专区**：规则与头像框专区一致，多选勾选套给对象；勾「我」用我方气泡（bubble-me，饱和底），勾联系人用对方气泡（bubble-them，浅底）。**专区气泡图优先**：一旦给某对象挂了专区气泡图，该对象气泡就以这张图为底，聊天主题里的气泡风格（柔雾圆角 / 利落小角 / 描边风）不再覆盖它的底色与描边；气泡风格只在**没挂图时**作为兜底形状与底色生效。
- **主题**：读取本文件夹里的 `themes.json`，每套一张文字卡片，点一下只套用该套的**主界面（桌面）图标**配色，不再带头像框、气泡和背景。

> 聊天页右上角「⋯」直接进入**完整记忆页**；记忆页页首是当前角色的**名字体色**和**签名字体色**两张取色卡片（各带「默认」复位按钮）。颜色只存在该角色档案里，切换到别的角色互不影响，重进聊天页按各自设置恢复，后续新建角色同样适用。记忆页原有功能全部保留：长期记忆录入、上下文条数、压缩摘要、记忆上限、保存设置、清空聊天记录、记忆列表；取色与记忆功能同屏并存、互不替代。

头像框离头像边缘多远，在「聊天主题」页的**头像框外扩距离**滑杆里调（px，0 = 紧贴头像边缘，默认 12px）。

这是**纯静态内置商店**：素材放在仓库里、选哪套只记在当前浏览器本地，不做账号和云端同步。

> 本发布包已自带两套示例主题：`pink-dream`（粉雾甜心）、`blue-star`（冰蓝星辰），素材为 SVG，每套含头像框、气泡、背景和 10 个配套线条桌面图标；框和气泡出现在对应专区里，图标随「主题」卡片套用。想换图或加新套，按下面格式替换/追加即可。

```
assets/themes/
├── themes.json            # 主题清单（下面有格式）
└── <主题包名>/
    ├── frame-me.png       # 我方头像框（可选，透明底 PNG）
    ├── frame-them.png     # 对方头像框（可选）
    ├── bubble-me.png     # 我方气泡（可选，透明底 PNG）
    ├── bubble-them.png    # 对方气泡（可选）
    ├── bg-lock.jpg        # 锁屏背景（可选）
    ├── bg-home.jpg        # 主页背景（可选）
    ├── bg-chat.jpg        # 聊天页背景（可选）
    ├── bg-messages.jpg    # 消息列表背景（可选）
    └── icons/             # 该套桌面图标皮肤（可选，文件名同第 6 节）
```

`themes.json` 格式：

```json
{
  "packs": [
    {
      "id": "pink-dream",
      "name": "粉色梦幻",
      "preview": "assets/themes/pink-dream/preview.png",
      "files": {
        "frameMe": "assets/themes/pink-dream/frame-me.png",
        "frameThem": "assets/themes/pink-dream/frame-them.png",
        "bubbleMe": "assets/themes/pink-dream/bubble-me.png",
        "bubbleThem": "assets/themes/pink-dream/bubble-them.png",
        "bgLock": "assets/themes/pink-dream/bg-lock.jpg",
        "bgHome": "assets/themes/pink-dream/bg-home.jpg",
        "bgChat": "assets/themes/pink-dream/bg-chat.jpg",
        "bgMessages": "assets/themes/pink-dream/bg-messages.jpg",
        "icons": {
          "messages": "assets/themes/pink-dream/icons/messages.png",
          "notes": "assets/themes/pink-dream/icons/notes.png"
        }
      }
    }
  ]
}
```

- `files` 里每一项都可以省略，省略的项套用主题时保留当前样式不变；
- 图片路径都是相对 `index.html` 的路径，扩展名 png/jpg/jpeg/webp 均可；
- 想新增一套主题：在 `themes/` 下建文件夹放图，再往 `themes.json` 的 `packs` 里加一条即可，不用改程序。

## 三、兜底规则（优先级）

1. **在小手机 App 内手动上传 / 选择的素材优先**；
2. 只有当某一项为空、你没在 App 里传过时，才会使用 `assets/` 文件夹里的同名默认图；
3. 文件夹里缺图不会报错，对应位置保持默认样式即可。

> 头像框、气泡这类需要透明底的素材，请用 **PNG 透明背景**；气泡也可用 **SVG 矢量**（缩放不失真）；背景图用 JPG 体积更小。

## 四、上传到 GitHub（网页端，不用装 Git）

1. 打开 <https://github.com> 登录，点右上角 **+ → New repository**；
2. 填仓库名（例如 `mini-phone`），选 **Public**，点 **Create repository**；
3. 在仓库页点 **Add file → Upload files**；
4. 把本发布包里面的 **`index.html` 和整个 `assets` 文件夹**一起拖进去（保持目录层级不变，`assets` 必须和 `index.html` 在同一层）；
5. 拉到底部点 **Commit changes**。

### 生成在线访问链接（GitHub Pages）

1. 仓库页进入 **Settings → Pages**；
2. **Source** 选 `Deploy from a branch`，**Branch** 选 `main`、目录选 `/ (root)`，点 **Save**；
3. 等 1～2 分钟，页面上方会出现类似 `https://你的用户名.github.io/mini-phone/` 的链接，打开即是部署好的小手机，默认素材会自动加载。

## 五、说明

- **本地自己上传会在本地显示**：在小手机对应页面的编辑 / 背景设置按钮里选图，图片会存进当前浏览器（IndexedDB / 本地存储），立刻在本机显示；这和 `assets/` 文件夹无关，不需要把图放进文件夹。
- 直接双击 `index.html` 本地打开也能玩；个别浏览器对本地文件夹读取有限制时，`assets/` 里的默认素材可能不显示，部署到 GitHub Pages 后即正常。
- 你的角色、聊天记录、未读数、经期记录等都保存在当前浏览器本地，**不会随网页上传**；换浏览器或清理浏览器数据后会回到初始状态。
- 想在 App 里临时换图：进对应页面的编辑 / 背景设置按钮上传即可，上传后会覆盖同名默认素材。
