# PI Coding Agent 演示与思考

> 来源：https://www.youtube.com/watch?v=fdbXNWkpPMY  
> 主讲：Lucas Meyer（Unity 联合创始人）  
> 时长：约 27 分钟  
> 日期：2024年

---

## 视频简介

Lucas Meyer 是 Unity 联合创始人，他在这次演讲中分享了自己使用 AI 编程代理（特别是 PI）的经验和最佳实践。这是一个关于如何有效地与 AI 编程代理协作的深度技术分享。

---

## 核心观点

### 1. 不要追逐新工具

> "我的建议是不要追逐每一个闪亮的新工具，只解决你实际存在的问题——很可能你还没到第九阶段。"

Steve Yegge 的技术成熟度模型：
- Stage 1-3: 新手
- Stage 4-6: 中级
- Stage 7-9: 专家

大多数人对 AI 代理的使用还处于早期阶段。

---

### 2. 推荐工具：Codex

> "我喜欢把 Codex 说是 Claude Code，但用于编程。如果 Claude 是你生日派对邀请的对象，Codex 就是这个有点刻板的德国工程师。"

但如果你要写软件，Codex 是更好的选择。

---

### 3. HTML 作为输出格式

> "1980 年代很酷，但在这些黑白色的小盒子里写代码简直是有病。"

使用 HTML 的优势：
- 可视化更好
- 有侧边栏导航
- 可以跳过不感兴趣的部分
- 比终端更易于阅读大量信息

提示词示例：
```
在 GitHub 上找一个repo，做深入分析，最后以单个 HTML 幻灯片形式呈现你的工作
```

---

### 4. Marble Madness 游戏

把代码库想象成一个 Marble Madness 关卡：
- 珠子（代理）需要在代码库中滚动
- 危险包括：
  - 不完整/错误的 MD 指令
  - 构建系统的 500 个警告被忽略
- 你的任务是优化代码库，让珠子顺利滚动

定期问自己：**什么能帮助代理更快达成目标？**

---

### 5. 评估是最重要的心智模型

> "在你派任务之前，想清楚你要怎么评估代理的工作。"

因为：
- 代理也需要知道什么时候算完成
- 这也适用于人类管理

评估方式可以包含：
- 要求录制视频演示功能
- 截图对比
- 直接运行代码

---

### 6. Evaluation Packs

让代理提交完整的评估包：

示例：
> "把你创建的网站录制成视频，展示所有功能鼠标操作，和其他材料一起放在单页幻灯片中"

这样做的好处：
- 更高效地评估
- 快速判断是否符合预期
- 防止代理作弊（必须真正运行代码）
- 发现 JavaScript 运行时错误

---

### 7. 为什么喜欢 PI

PI 的特点：
- **可定制**：可以自己写扩展
- **精确的上下文管理**
- **可以热重载**：修改代码后立即生效

关键点：
> "我们还处于非常早期的阶段，没有人知道什么样的 AI 助手是真正符合人体工程学的。重点是不断尝试，看看什么有效。"

---

### 8. 上下文管理 (`\tree`)

PI 提供的上下文管理功能：
- `\tree` - 查看整个上下文树
- 可以回到之前的分支
- 可以选择 summary 或 no summary

**重要原则**：
- 上下文超过 50% 会进入"变笨"区域
- 保持上下文在 50% 以下
- 不需要的对话可以 discard

---

### 9. 虚拟终端

问题：长时间运行的命令缺乏可见性

解决方案：创建虚拟终端，让代理实时显示进度
- 可以看到 spinner、颜色、重绘
- 方便调试

验证方式：
- 让代理生成测试程序
- 每隔几秒截图，制成动画 GIF
- 在 HTML 中展示

---

### 10. 自构建软件（Barbapapa 软件）

Barbapapa 是 1970 年代的一部卡通，里面的角色可以变形以适应任何冒险需求。

> "软件也可以是这样——不是一个人写一次几千人用，而是一个程序员写出基础，在使用时它变形为适合你和当前问题的形状。"

PI 就可以做到：
- 在运行时动态修改自身
- 热重载 `/reload`
- 自己读取自己的文档来学习

---

## 技术要点总结

| 要点 | 说明 |
|------|------|
| 使用 HTML 输出 | 更易读，有导航 |
| 评估先行 | 派任务前想好怎么验证 |
| Evaluation Pack | 截图+视频+GIF |
| 保持上下文低 | < 50%，否则会变笨 |
| 善用 `\tree` | 管理上下文分支 |
| 虚拟终端 | 增加长时间命令的可见性 |
| PI 可定制 | 自己写扩展，工作流自定义 |

---

## 完整 Transcript

```
0:01 [clears throat]
0:02 >> Everyone, my name is Lucas Meyer.
0:05 I spent most of my life,
0:09 my working life on game engines and games.
0:13 One of them we managed to make quite popular, it's called Unity.
0:17 And um turns out the robots can do programming.
0:26 I don't know about you, but I did not really have this on my bingo card.
0:33 I'm still I'm still sort of trying to cope with this.
0:38 Um I am playing around with new ideas for what a game engine might look like
0:41 if you make it for agents or humans and agents instead of only humans.
0:48 Um I host a call it like a coping session bi-monthly for brownfield programmers
0:53 that decided that they want to be really good at all this AI stuff,
0:57 but that they realize that um it's actually not so easy.
1:09 Actually, who here is really good at using the AI agents?
1:12 One?
1:15 >> [laughter]
1:19 >> Um so, for the rest of us
1:23 My question is are you at stage nine?
1:26 No, I am absolutely not at stage nine and I have a lot of opinions on the stage nine people.
1:30 Um Let me begin by saying like my advice is to not chase every shiny new tool
1:35 and only solve the problem you actually have, which is probably not at stage nine.
1:44 That said, um here's my shiny tools.
1:47 All right. I like to use Codex. Um I like I like to joke that it's like Claude code,
1:54 but for programming. Maybe Claude is someone you'd invite to your birthday
1:58 and Codex is this sort of autistic German. Um But if you want to write software, I really I'm going for Codex.
2:14 All right. Um This is basically a snapshot of all the things that I learned
2:19 that works for me, don't work for me.
2:23 One of the things that work for me is embracing HTML as a output form factor.
2:29 Um I, you know, the 1980s were cool, but coding agents in these small black and white boxes who like that is crazy.
2:37 Um So, I like to do my prompts kind of like this.
2:40 I try to find a repo on the monumental GitHub repo.
2:45 I ask for like do a deep dive analysis and then a lot of the prompts I just end with present your work as a single HTML slide deck.
2:55 And if you do that instead of a coding agent, you get something like this.
2:58 With like this How do you call this? Like index on the left and I just find this like such a much more pleasant way to consume large amounts of information.
3:12 It's also a much more pleasant to sort of like skip over stuff than when you read it from a terminal.
3:19 There's no reason we should, you know, go back to that part of the '80s.
3:26 Um Making your code base agent friendly. This is a game. Who knows this game?
3:31 Uh some old-timers here. It's called Marble Madness. It's from the '90s.
3:37 Um I like to pretend that the marble is your coding agent and the level is your repo.
3:45 And it's your job for this marble to roll down your repo very conveniently.
3:54 However, there's all sorts of hazards like the marble could fall off the cliff.
4:01 For instance, if your agent's MD instructions are incomplete or wrong.
4:09 Um if your build system that you use, if it has been spewing out 500 warnings for the last 2 years
4:16 and you tell everyone, "Yeah, yeah, yeah, you know, ignore that." The agent's going to go off track with that.
4:28 And there's all sorts of like your job is basically to change the repo so that the ball will fall down smoothly.
...
5:55 Obviously, I ask it to report that stuff in HTML for me.
6:01 This is one that I was working on the other day. It gives some info on how the session was going
6:10 and then here it had some frictions.
...
7:40 And I showed the share. Let me go back to this topic actually.
7:48 Evaluating agent work. I think this is the biggest mental shift that made the biggest difference for me
7:55 is thinking about how you're going to actually evaluate the agent's work, right?
8:07 Like what you're going to do? Like what is it that you're going to do?
8:22 And my advice is to ask yourself this question before you send the agent on its task.
8:34 And it turns out that agents really like to know ahead of time how you're going to evaluate the results
8:41 because it also gives them a lot of clarity on when they are done and when they're not done.
8:47 This is actually also a great tip for humans.
9:03 Okay, so you put it in the beginning. You tell it how you will evaluate.
9:16 So, on the Steve Yegge stage nine, there's like agent swarms and agents starting agents and all these things.
9:27 I'm not like I'm not having any of that, but you might see on the left side here.
9:45 In this new world, I am absolutely the bottleneck.
9:48 And it's act like if a agent does like an hour of work, it's actually a ton of work to evaluate it.
10:03 So, if I'm the bottleneck of my whole little software factory here,
10:09 and I'm like the evaluation of the work is the bottleneck, let's try to have the agent do more of it.
...
12:05 Additionally, it also helps the agent to not cheat.
12:19 Um if you force it to make a video, it has to open it in Chrome or whatever and it will run all the JavaScript
12:30 and if there's an error there, it will find it and if it fails to actually do these commands, it will notice it.
...
13:12 Um I am in this rabbit hole of Pi. Pi is a coding agent.
13:18 The rest of this talk is my love letter to Pi.
13:23 Uh Pi is not Cloud Code. It is not Codex. You can use whatever model you want.
13:33 Um we just uh you know, we just did a poll and it turns out none of you know what we're doing with coding agents.
13:48 We're so early. We have no idea what an ergonomic AI assistant actually looks like
13:54 and that's why in this phase it's so important to just try endless and throw it against the wall and see what sticks.
14:16 What is not amazing is waiting for some Cloud Code guys in San Francisco to come up with the workflow
14:25 that is sort of like middle of the road for everyone that might or might not work for you.
14:31 And that is why I love Pi because it allows you to do these things.
14:38 Let me start off with the context management.
14:44 So, I was rehearsing this thing in the back and I have all this stuff in my session here.
14:56 I'm going to do {slash} tree. Let me actually Can you guys read that?
14:59 And you'll notice that it's not linear, but that I've actually gone into different branches.
15:20 And what this does is it brings me back to the beginning of the context. I get all that context back.
...
19:14 Um if you do argue with them or if you if you say like, okay, forget about it.
19:29 You continuously pay for this side quest to be in your context. You pay for it in tokens and you pay for it in intelligence
19:40 because once your context gets longer, like once you get into the 50, 60% range, you enter like this dumb zone
19:51 If like if I see that go above 50, I get very nervous. I try to always make sure I am below 50.
...
22:50 And for this one, I asked it to write a single page HTML file.
23:55 Right? And then run both my my virtual terminal code path against pi's own code path over there
24:31 so that I can quickly see that it that matches.
...
25:19 Software finishes and extends and configures itself while it is running on the user machine,
25:30 I find mind-blowing and is amazing for an agent.
25:35 And I actually like to call this um Barbapapa software.
25:42 Uh Barbapapa is this cartoon from the '70s where you have all these characters and they go on adventures.
25:56 And when they go on an adventure, they are able to shape-shift in whatever form is required for the adventure at hand.
26:13 And software could be like this. You could have software that instead of that one programmer writes it once
26:19 and thousands of people use it, that a programmer writes sort of like a base for the software
26:29 and then when you use it, it sort of like morphs in morphs itself into whatever shape is good for you
26:35 So pi can do that.
26:40 Um can it also Oh. Ooh. Ooh, it's ready. Let's try.
26:42 So another cool thing with pi, you can do slash reload.
26:44 So it has hot reload for its own code changes that it do.
27:00 All right, I'm going to end on that. Thanks, everyone.
```

---

## 相关资源

- PI Coding Agent: https://pi.codes/
- Codex: OpenAI 的编程代理
- Steve Yegge 技术成熟度模型
- Marble Madness: 经典 Atari 游戏
- Barbapapa: 1970 年代法国卡通

---

*Last updated: 2026-06-04*