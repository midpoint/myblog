+++
title = "使用Gemini + Suno 编写自己的歌"
date = 2026-12-10T14:39:47+08:00
draft = true
tags = []
categories = []
+++

很简单，分工是：**Gemini 负责词和曲风设计，Suno 负责作曲演唱**。具体流程：

**第一步：用 Gemini 写词**

给它说清四件事：主题、情绪、曲风、语言。比如：「写一首中文流行歌，主题是深夜加班回家路上，情绪疲惫但温暖，要主歌两段+副歌+桥段，副歌要有一句能记住的钩子。」

写完再让它顺手产出两样东西，直接复制去 Suno 用：

- 带结构标记的歌词：`[Verse]`、`[Chorus]`、`[Bridge]` 这种英文方括号标签，Suno 靠这个分段
- 一段英文的 Style 描述词，比如 `mandarin pop ballad, warm female vocal, piano and acoustic guitar, melancholic but hopeful, slow tempo`

词不满意就让它单独改副歌或换韵脚，比自己憋快得多。

**第二步：Suno 生成**

1. 打开 suno.com 登录，进 Create
2. 切到 **Custom** 模式（不要用默认的简易模式）
3. Lyrics 框粘贴带标记的歌词，Style 框粘贴 Gemini 给的英文描述，填标题
4. 纯音乐就打开 Instrumental；要人声就关掉
5. 点 Create，一次出两版，挑顺耳的那个

**第三步：打磨**

- 某一版整体好但太短：用 **Extend** 往后接
- 想要同一首歌换个编曲：用 Cover/Remix，保留旋律换风格
- 副歌好、主歌差：把副歌那版 Extend 时从副歌前接，让它重长主歌
- 定稿后下载 MP3（或 WAV，付费版才有）

**几个实用的点**

- Style 描述用英文效果明显更好，乐器、声线（male/female、raspy、falsetto）、年代感（80s city pop、90s mandopop）都可以写进去
- 歌词里可以在段落标签里加演唱提示，如 `[Chorus: powerful, layered harmonies]`
- 免费版每天有额度，只够试错；**商用发布要用付费版**，免费版生成的歌版权不在你这边，别直接拿去上架
- 同一首歌想保持同一个「歌手」音色，用 Persona 功能把满意那版的声音存下来复用

你先想好第一首要写什么主题、什么曲风，我可以直接帮你把歌词和 Style 描述词都写好，你复制进 Suno 就能生成。


---
写好一首，标题就叫《灯还亮着》，钩子句是副歌那句「只要家里灯还亮着，这条路就不算长」。下面这份是直接能粘进 Suno 的版本，结构标记都加好了：

---

[Verse 1]  
凌晨一点的电梯 镜子里的我有点陌生  
西装皱了 眼睛红了 肩膀比昨天更沉  
地铁末班车晃晃悠悠 载着半城的困  
我把白天的委屈 悄悄留在了车门外

[Verse 2]  
手机屏幕亮了一下 是你发的照片  
孩子抱着枕头睡了 小脚丫露在被子外面  
你说锅里温着粥 回来路上慢一点  
那一瞬间忽然觉得 这点累不算什么亏欠

[Chorus]  
只要家里灯还亮着 这条路就不算长  
再冷的夜 也有人为我留一扇窗  
推开门 卸下所有的逞强  
你们睡得安稳 就是我拼命的奖赏  
只要家里灯还亮着 心就不会慌  
再远的路 走着走着就闻到饭香  
这一生 风风雨雨又何妨  
回头有灯 身后有岸 眼前有光

[Bridge]  
爸妈的白发 又多了几根  
孩子的问题 一个比一个难  
我不能停啊 也舍不得停  
把日子过成你们喜欢的样子 是我最笨的浪漫

[Final Chorus]  
只要家里灯还亮着 这条路就不算长  
再冷的夜 也有人为我留一扇窗  
推开门 卸下所有的逞强  
你们睡得安稳 就是我拼命的奖赏

---

**Suno 的 Style 框粘贴这段：**

```
mandarin pop ballad, warm male vocal with slight huskiness, piano and acoustic guitar, gentle strings in chorus, melancholic verses building to a warm uplifting chorus, slow to mid tempo, heartfelt and cinematic
```

两个小提示：生成时如果副歌不够抓耳，把 Style 里加上 `catchy memorable chorus hook` 再跑一版；桥段想更催泪，可以在 Bridge 标签改成 `[Bridge: soft, almost spoken, emotional]`。生成出来哪版好听，把链接发我，我帮你听着挑毛病、改词再战。

---
![](Pasted%20image%2020261210144050.png)

---
https://suno.com/s/pDnpV8TiIROo47zs
https://suno.com/s/dijupz5y911m8A0o

---
RVC（Retrieval-based Voice Conversion）就是干这个的：把你最满意的那版 Suno 人声训成一个「音色模型」，以后每首新歌的人声都过一遍这个模型，出来的就都是同一个「歌手」在唱。流程分三段：

**一、备素材（最关键的一步）**

1. 选定一版你最喜欢的声线（比如刚才低沉那版，或者亮嗓那版）
2. 把那首歌下载下来，用 **UVR5** 或 Demucs 把人声和伴奏分离，只要**干声人声**
3. 素材要求：干净、无混响无和声的人声，总时长最好 10 分钟以上。单首歌只有 3 分钟不够，你可以拿同声线的几首歌的人声拼起来，或者同一首歌多生成几版同 Persona 的歌凑素材

**二、训练模型**

工具推荐 **Applio**（RVC 的现代化分支，界面友好、还在维护），或者原版 RVC WebUI：

1. 预处理：把干声切片（自动完成）
2. 提取特征：音高算法选 **rmvpe**，再提 HuBERT 特征
3. 训练：采样率 40k/48k，总轮数 200–300 epochs，batch size 看显存（8G 显存填 8–12 就行），半小时到两小时出模型
4. 生成 index 索引文件——这一步别跳过，音色像不像七成靠它

硬件：有一张 N 卡（哪怕 3060）就能练；没有的话用 Colab 免费 GPU 也能跑。

**三、转换新歌（日常使用）**

1. 新歌从 Suno 生成后，同样分离出人声和伴奏
2. 人声送进 RVC 模型转换，几个参数记住：
    - **Transpose（变调）**：源人声和目标音色音域差多少就调多少，男声转男声一般 0，差太多唱不上去就 ±2 试
    - **Index Rate**：0.6–0.75，越高越像目标音色，太高会糊
    - **Protect**：0.33 左右，保住气声和咬字辅音
3. 转换后的人声和原伴奏重新混音对齐，导出成品

**和 Suno 自带 Persona 的区别**：Persona 只能在 Suno 内部复用，换个平台就没了；RVC 模型是你自己的文件，任何歌、任何来源的人声都能转过去，音色资产攥在自己手里。代价是多了分离和混音两道手工。

一句提醒：只能拿你自己生成的声线练，别去克隆真人歌手的嗓子，那个发出去要出事。

你要动手的话，我可以按你的电脑配置（显卡型号告诉我）给你一份 Applio 的逐步安装+训练清单，照着点就行。

https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI

