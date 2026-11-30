# 三张提示词（定稿）

直接复制使用。中文版给国内图像模型，英文版给 GPT 系图像模型。

## 垫图说明

传两张参考图：
- 第一张：定手的绿粉渐变、洋红描边和粉色颗粒底
- 第二张：定孙悟空的粉色尖刺剪影

垫图指令（放在提示词前）：

> Use the attached image 1 as the style reference for the hands, gradient and grain background. Use image 2 only for the Sun Wukong silhouette style — flat pink spiky hair, green geometric face, solid color blocks, no texture. Combine them as described below.

## 第一张：被操控

> 新中式数字拼贴竖版海报（2:3），纯画面无文字。粉色渐变背景，上浅粉下玫红，全画面细密半调网点颗粒。画面中只有三只巨大的几何多边形手和一位孙悟空：三只手从上方两侧与下方同时向中心紧紧靠拢，占据画面绝大部分，手指靠得极近但不闭合，手为绿粉渐变切面，洋红描边与如意云纹。中央狭小的半透明竖矩形里，孙悟空头戴金箍、手持金箍棒，昂首抬头上望，姿态桀骜不屈；数根极细红线从上方手指垂下，绷直地牵着他的手腕和金箍棒。孙悟空是扁平矢量剪影：粉色尖刺状毛发向左后方扬起，绿色几何化侧脸，纯色块平涂，边缘锐利干净，无内部线条、无水墨质感、无颗粒纹理、无渐变过渡。中心紧、四周松，压迫感强。

## 第二张：夺线

> 新中式数字拼贴竖版海报（2:3），纯画面无文字。粉色渐变背景，上浅粉下玫红，全画面细密半调网点颗粒。画面中只有三只巨大的几何多边形手和一位孙悟空：三只绿粉渐变切面、洋红描边与如意云纹的手占据画面绝大部分，此刻被从中间拽得倾斜扭转。中央狭小的半透明竖矩形里，孙悟空反手攥住一把极细红线、身体后仰发力，金箍棒斜挎在背，姿态由被牵制转为掌控。孙悟空是扁平矢量剪影：粉色尖刺状毛发向左后方扬起，绿色几何化侧脸，纯色块平涂，边缘锐利干净，无内部线条、无水墨质感、无颗粒纹理、无渐变过渡。压迫感中出现松动，紧绷转折。

## 第三张：执线

> 新中式数字拼贴竖版海报（2:3），纯画面无文字。粉色渐变背景，上浅粉下玫红，全画面细密半调网点颗粒。画面中只有三只巨大的几何多边形手和一位孙悟空：三只绿粉渐变切面、洋红描边与如意云纹的手占据画面绝大部分，像提线木偶一样被悬吊着、牵引着，被动地倾斜张合。画面中央偏上，孙悟空头戴金箍、手持金箍棒，从容举起一手，握着一把极细红线的线头，线的另一端连向三只手，姿态昂扬掌控全局。孙悟空是扁平矢量剪影：粉色尖刺状毛发向左后方扬起，绿色几何化侧脸，纯色块平涂，边缘锐利干净，无内部线条、无水墨质感、无颗粒纹理、无渐变过渡。压迫感反转为掌控感。

## 英文共用前后缀

前后缀共用，只替换中间动作句：

> Neo-Chinese digital-collage vertical poster, 2:3, image only, no text. Pink gradient background — pale pink at top, rose-magenta at bottom — fine halftone dots and grain covering the whole image. Three enormous geometric hands with faceted green-to-pink gradient surfaces, vivid magenta outlines and ruyi-shaped ornaments, matte, no realistic skin. Sun Wukong as flat vector silhouette — pink spiky hair sweeping back, green geometric face, solid color blocks, sharp clean edges, no inner lines, no ink texture, no grain, no gradient. **[动作句]**. Generous negative space, restrained mood.

动作句：

- 第一张：`three hands pressing tightly toward the center from both sides above and below, fingers nearly touching but not closed, Sun Wukong standing tall and defiant inside a small translucent vertical rectangle, thin red threads from fingertips taut and holding his wrists and staff`
- 第二张：`three hands tilting and twisting passively as Sun Wukong seizes the red threads and pulls hard, his staff slung across his back, control reversing`
- 第三张：`Sun Wukong calmly holding the ends of a bundle of thin red threads, the three hands suspended like marionettes, swaying and opening under his command`
